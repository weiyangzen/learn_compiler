# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/Kconfig

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/Kconfig`
- Purpose: Kconfig options for the Emulex/ServerEngines BladeEngine `be2net` driver family.
- Important symbols/config:
  - `BE2NET`: main tristate driver option, depends on `PCI`.
  - `BE2NET_HWMON`: optional hwmon exposure, depends on `BE2NET && HWMON`, default `y`.
  - Chip-family gates: `BE2NET_BE2`, `BE2NET_BE3`, `BE2NET_LANCER`, `BE2NET_SKYHAWK`, all default `y`.
  - Warning comment when all family options are disabled.
- Dependencies: Kconfig relationships only.
- Integration role: lets one source tree target multiple ASIC families while compiling out unsupported paths via preprocessor guards in headers/code.
- Risks:
  - Disabling all family booleans while keeping `BE2NET` enabled leaves a nominally built but intentionally useless configuration, called out by the warning comment.
  - `BE2NET_HWMON` has a careful built-in/module dependency to avoid invalid `y/m` combinations.
- Study notes: these booleans directly control macros in `be.h` such as `lancer_chip()`, `skyhawk_chip()`, `BE3_chip()`, and `BE2_chip()`.
