# Research: sources/bpf-next/drivers/net/fddi/skfp/h/targethw.h

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/targethw.h`
Purpose: hardware-facing adapter state definition for this driver port, combining generic SMT/HWM state with OS/bus-specific fields.

- Important symbols: `struct s_smt_hw` is the core object; it holds I/O base `iop`, IRQ/DMA/EPROM info, PCI-only fields (`slot`, `pci_handle`, `phys_mem_addr`, `hw_state`, `hw_is_64bit`), timer bookkeeping, FDDI addresses, MAC parameters/counters, and embedded `struct s_smt_fp fp`.
- Configuration gates: `PCI`, `TAG_MODE`, `MULT_OEM`, `SYNC`. `STARTED`/`STOPPED` are defined only in the PCI section and are used by runtime logic like descriptor repair/clear paths.
- Dependencies: includes `skfbi.h` plus either `fplus.h` or `fplustm.h`; assumes definitions of `struct fddi_addr`, `struct mac_parameter`, `struct mac_counter`, `struct s_smt_fp`.
- Integration role: this is the hardware sub-structure hanging off the broader SMT context (`smc->hw`). Runtime code in `hwmtm.c`, `hwt.c`, and PCM/PLC control accesses these members extensively.
- Risks: structure shape depends heavily on preprocessor configuration, so cross-file expectations must match build flags exactly. `HW_PTR` defaults to `void __iomem *`, so misuse as plain host memory would be unsafe.
- Study notes: map `smc->hw.*` references in C files back to this struct first; it is the anchor for register access state, queues, MAC parameters, and timer state.
