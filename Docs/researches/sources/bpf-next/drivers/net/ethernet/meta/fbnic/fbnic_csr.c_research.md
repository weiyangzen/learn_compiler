# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.c

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.c`
- Purpose: implements CSR dump sizing/export and register self-test logic for the Meta NIC.
- Important symbols: `fbnic_csr_sects[]` enumerates dumpable CSR sections; `fbnic_csr_get_regs_rpc_ram()` special-cases non-linear RPC RAM dumps; `fbnic_csr_get_regs()` emits a versioned register dump; `pattern_test[]` and `fbnic_csr_regs_test()` implement a writable-bit/pattern self-test over queue registers.
- Dependencies: `fbnic.h` for MMIO helpers and CSR constants/macros like `FBNIC_CSR_START_*`, `FBNIC_QUEUE_*`, `rd32/wr32`.
- Integration role: likely supports ethtool/debug/self-test paths and any diagnostic register collection facility. The self-test assumes the interface is offline and hardware will be reset afterward.
- Risks: the dump format is versioned only by a hardcoded `regs_version = 1u`; any consumer must stay aligned. The self-test writes real hardware registers and relies on comments, not enforcement, for the “interface offline/reset after test” precondition.
- Study notes: the RPC RAM dump is the main special case; everything else is linear section dumping. For diagnostics work, pair `fbnic_csr_regs_len()` with `fbnic_csr_get_regs()` to understand the serialized layout.
