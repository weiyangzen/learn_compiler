# Research: sources/binutils-gdb/sim/testsuite/m32c/blinky.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/m32c/blinky.s`
- Purpose: sample endless-loop M32C program to blink simulator LEDs by writing to a device-mapped address.
- Important symbols/configuration: `_start`, `top`, and `loop`; writes `r0h` to `[a0]` at address `0xe1`, with a delay loop in `r1`.
- Dependencies/integration: standalone sample, not a pass/fail harness-driven testcase.
- Risks: infinite loop by design; meaningful only if simulator models the LED MMIO side effect.
- Study notes: useful as a simple device-output demo rather than a regression.
