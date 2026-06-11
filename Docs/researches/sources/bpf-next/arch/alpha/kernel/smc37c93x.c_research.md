# Research: sources/bpf-next/arch/alpha/kernel/smc37c93x.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/smc37c93x.c`
- Minimal early-init support for SMC FDC37C93X “Ultra I/O” chips used on some Alpha boards; it detects config mode, enables serial/parallel/keyboard/FDC logical devices, and leaves IDE alone.
- Important symbols: `SMCConfigState`, `SMCDetectUltraIO`, `SMCEnableDevice`, `SMCEnableKYBD`, `SMCEnableFDC`, `SMC93x_Init`; constants for logical devices, config registers, and default COM/LPT interrupts.
- Dependencies/integration: raw port I/O only; called from `alphapc164_init_pci()` in `sys_cabriolet.c`, with interrupts locally disabled during the whole programming sequence.
- Risks/study notes: configuration is hardcoded to default port/IRQ choices; detection retries fixed addresses `0x3F0` and `0x370`; no abstraction for per-board routing differences; unlike `smc37c669.c`, this code has no shadow config/state reconciliation.
