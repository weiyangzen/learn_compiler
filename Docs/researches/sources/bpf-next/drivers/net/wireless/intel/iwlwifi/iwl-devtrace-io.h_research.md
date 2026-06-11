# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-io.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-io.h`
- Declares tracepoints for CSR/PRPH IO reads and writes, IRQ/MSIX observation, and ICT reads. Events capture offsets, values, and selected interrupt metadata (`inta_fh`, `inta_hw`, default-vector flag).
- This is low-level transport observability useful for register sequencing and interrupt debugging. Risks/study points: trace formats expose raw addresses/values, and the MSIX event assumes `msix_entry->entry` is the interesting stable identifier.
