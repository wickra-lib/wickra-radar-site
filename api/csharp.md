# C#

Idiomatic .NET over the C ABI. Construct a `Radar` from a JSON spec, then drive it
with `Command(json) -> json`.

```bash
dotnet add package Wickra.Radar
```

```csharp
using Wickra.Radar;

var spec = """
{"symbols":["AAA"],
 "signals":[{"kind":"funding_flip","params":[0.0005],"weight":2.0}],
 "threshold":0.0}
""";

using var radar = new Radar(spec);
var response = radar.Command("""
{"cmd":"scan","events":{"AAA":[
  {"kind":"derivatives","ts":1,"open_interest":100.0,"funding_rate":0.0004,"mark_price":100.0},
  {"kind":"derivatives","ts":2,"open_interest":101.0,"funding_rate":-0.0004,"mark_price":100.0}]}}
""");
Console.WriteLine(response); // one alert: the funding rate changed its sign
```

Targets .NET 8.

## More

- [NuGet](https://www.nuget.org/packages/Wickra.Radar)
- [Source & examples](https://github.com/wickra-lib/wickra-radar/tree/main/examples/csharp)
