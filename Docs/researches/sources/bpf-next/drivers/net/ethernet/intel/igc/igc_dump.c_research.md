# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_dump.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_dump.c`
- Purpose: debug-only dump utilities for registers and TX/RX ring contents.
- Important symbols/configuration: `igc_reg_info_tbl[]` lists a small curated register set; `igc_regdump()` special-cases per-queue register arrays; `igc_rings_dump()` prints queue summaries, descriptor contents, DMA addresses, timestamps, and optionally packet data; `igc_regs_dump()` iterates the table.
- Dependencies: uses `netif_msg_*` runtime debug gating, `IGC_{TX,RX}_DESC` accessors, descriptor unions, DMA helper macros, `print_hex_dump()`, and various ring fields from `struct igc_ring`.
- Integration role: operational debugging aid for developers/support when message level enables hardware / TX done / RX status / packet data traces.
- Risks/study notes: heavy logging and full packet hex dumps can leak traffic contents and be expensive. The code assumes descriptor/ring memory remains coherent while dumping; output is best-effort diagnostics, not a synchronized snapshot.
