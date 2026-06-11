# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_intel.h

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_intel.h`
Shared Intel NTB internal interface header: device IDs, control/status bit definitions, common structs, and generation-detection helpers.

- Enumerates all supported Intel NTB PCI device IDs from legacy JSF/SNB/IVT/HSX/BDX through SKX, ICX, GNR, and DMR.
- Defines generic NTB control bits (`NTB_CTL_*`), link-status decoding macros (`NTB_LNK_STA_*`), unsafe API flags, and BAR masks used across generations.
- Key abstraction structs are here: `intel_ntb_reg` for per-generation behavior, `intel_ntb_alt_reg` for self/peer register block offsets, `intel_ntb_xlat_reg` for translation-register layout, `intel_b2b_addr` for fixed B2B addresses, `intel_ntb_vec` for IRQ bookkeeping, and `intel_ntb_dev` for the full driver instance.
- `intel_ntb_dev` is the main state hub: NTB core object, B2B overlay configuration, cached link/db state, spinlock-protected mask cache, interrupt allocations, register vtables, MMIO pointers, errata flags, DebugFS nodes, and Gen4 `dev_up` state.
- Inline `pdev_is_gen1`/`pdev_is_gen3`/`pdev_is_gen4`/`pdev_is_gen5`/`pdev_is_gen6` select the generation-specific init path in probe.
- Integration role: every Intel source file depends on this header; it is the common contract that lets `ntb_hw_gen1.c` host the module entry while later-generation files plug into it.
- Study note: this is the best starting point for the Intel subset because it defines both the runtime object model and the generation split.
