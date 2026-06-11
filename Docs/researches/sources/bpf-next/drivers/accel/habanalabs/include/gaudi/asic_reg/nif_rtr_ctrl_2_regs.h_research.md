# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_2_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_2_regs.h`
- Purpose: register define header for `NIF_RTR_CTRL_2`, again auto-generated and intended as a machine-readable MMIO map.
- Important symbols/configuration: base starts at `0x3A6108`; same control domains appear: permission select, HBM/SRAM polynomial tables, HBM/PCI/SRAM rate limiting and timeouts, E2E read/write counters, non-linear HBM/SRAM selection and offsets, secure/private AW and AR ranges, and RGL latency/token/bank/watchdog controls.
- Dependencies: include guard plus external driver code for actual register access and any bitfield packing/unpacking.
- Integration role: defines the third replicated RTR control block’s address surface; identical symbol structure to `_0`/`_1` makes it suitable for per-instance selection in shared code paths.
- Risks/study notes: this file is ABI-relevant because the absolute addresses are the hardware contract. There is no type safety around instance selection or channel/index numbering. The strong regularity across files suggests generation from a template; debugging should focus on offset families rather than individual defines first.
