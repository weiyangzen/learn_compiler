# Research: sources/bpf-next/drivers/input/Makefile

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/input/Makefile`
Purpose: Kbuild manifest for the input subsystem.

Important symbols and configuration:
- Builds `input-core.o` from `input.o`, `input-compat.o`, `input-mt.o`, `input-poller.o`, `ff-core.o`, `touchscreen.o`, `touch-overlay.o`.
- Maps config flags to standalone objects (`ff-memless.o`, `input-leds.o`, `mousedev.o`, `joydev.o`, `evdev.o`, `apm-power.o`) and subdirectories.

Dependencies:
- Directly keyed off `CONFIG_INPUT*`, `CONFIG_RMI4_CORE`.

Integration role:
- Controls which input core pieces and drivers are linked into the kernel/module set.
- `obj-$(CONFIG_INPUT_APMPOWER) += apm-power.o` is the only build hook for the APM bridge in this subset.

Risks:
- None locally; but ordering/grouping can matter for link composition and module boundaries.

Study notes:
- This file is the source-to-config map for the input subtree.
- Useful for checking whether a symbol produces a module or contributes to a composite object.
