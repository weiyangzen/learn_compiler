# Research: sources/binutils-gdb/sim/ppc/device_table.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/device_table.c`
Provides generic helper callbacks and the global device descriptor table used to instantiate devices by name. Important functions are `generic_device_init_address` (scans `attach-addresses`, `assigned-addresses`, `reg`, `alternate-reg` and attaches ranges upward), generic encode/decode/attach-size translation helpers, passthrough address/DMA callbacks, and the `ob_device_table`/`device_table[]` assembly including `hw.c`. Integration ties device tree parsing to concrete device callback tables. Risks/study notes: generic attach/size conversion only supports effectively 32-bit addresses/sizes and errors otherwise; `#include "hw.c"` means build composition is source-generated/static rather than runtime registration.
