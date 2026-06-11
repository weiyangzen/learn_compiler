# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_ls2k.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_ls2k.c`
- **Purpose:** Loongson-2K-specific KCS register backend for the generic SI engine.
- **Important symbols/config:** Versioned MMIO accessors `ls2k_mem_inb_v0/v1` and `ls2k_mem_outb_v0/v1`; hardware register offsets like `LS2K_KCS_REG_STS`, `LS2K_KCS_REG_DATA_IN/OUT`, FIFO head/tail registers, and status bits `LS2K_KCS_STS_*`.
- **Dependencies:** Uses MMIO helpers, bitfield macros, platform-driver APIs, and `ipmi_si_add_smi()` with `ipmi_kcs_si_info`.
- **Integration role:** Provides `io_setup` and register read/write semantics for a specific hardware block, then delegates everything else to `ipmi_si_intf.c`.
- **Risks:** `ioremap(io->addr_data, io->regspacing)` maps only `regspacing` bytes, and probe sets `regspacing` to full resource size; that overloading works here but is semantically confusing. The v0/v1 accessors encode device-specific FIFO semantics and silently drop writes when IBF/FIFO-full conditions are present.
- **Study notes:** Version probing is hardware-defined via `LS2K_KCS_VERSION`. The backend exposes only KCS/MMIO; no IRQ setup is shown here, so operation appears polled unless another layer populates IRQ handling.
