# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/csr.h

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/csr.h`
- Purpose: defines CSR/HBUS register offsets and bitfields for device control, interrupt handling, EEPROM access, GP control, and indirect internal-memory/peripheral access.
- Important symbols/configuration: `CSR_INT*`, `CSR_FH_INT_*`, `CSR_GP_CNTRL_*`, `CSR_RESET_*`, `CSR_EEPROM_*`, `HBUS_TARG_*`; `CSR_INI_SET_MASK` is the core interrupt enable mask; comments distinguish CSR registers (direct PCI access) from HBUS/internal resources (require NIC access).
- Dependencies/integration: consumed by `common.h` inline MMIO helpers and low-level PCI/power/interrupt code. The constants are ABI-critical because they encode the exact hardware register layout.
- Risks/study notes: comments carry operational rules not enforced by types, especially when to use `_il_rd/_il_wr` vs `il_rd/il_wr`. Misusing CSR vs HBUS paths, or forgetting wake/access sequencing, would create hard-to-debug hangs or invalid register reads.
