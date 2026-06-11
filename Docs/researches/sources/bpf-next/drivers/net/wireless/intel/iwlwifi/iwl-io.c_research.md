# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.c`
- Purpose: thin traced IO wrapper layer over transport read/write primitives, plus polling helpers, peripheral access helpers, FH/RFH register dumps, and NMI forcing/sync logic.
- Important symbols: `iwl_write{8,32,64}()`, `iwl_read32()`, `iwl_read/write_direct*()`, `iwl_read/write_prph*()`, polling helpers (`iwl_poll_bits_mask`, `iwl_poll_direct_bit`, `iwl_poll_prph_bit`), `iwl_force_nmi()`, `iwl_dump_fh()`, `iwl_trans_sync_nmi_with_addr()`.
- Dependencies: relies on `iwl_trans_*` accessors/locking, device-family enums, PRPH/FH register constants from `iwl-prph.h`/`iwl-fh.h`, and PCIe activation via `iwl_pcie_gen1_2_activate_nic()`.
- Integration role: shared service layer for higher-level code that needs safe register access, explicit NIC-access acquisition, or debug dumping without binding directly to PCIe internals.
- Risks/study notes: direct/prph helpers return sentinel values (`0x5a5a5a5a`) on failed NIC access, which callers must treat as hardware-failure-like; `iwl_write64()` is split into two 32-bit writes, so ordering/atomicity are device-defined rather than guaranteed here; debug dumps only print 32-bit reads even for some 64-bit RFH base registers.
