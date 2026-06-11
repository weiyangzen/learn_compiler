# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_reg.h

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_reg.h`

- Purpose: register and address-map definition header for the MCS hardware blocks.
- Important symbols/configuration: nearly every macro computes an MMIO offset, often switching between CN10K-B and CNF10K-B layouts via `if (mcs->hw->mcs_blks > 1)`. The file covers MIL/HIL/link/global registers, PAB/PEX/BBE/CPM/CSE blocks, FlowID TCAM tables, SecY/SC/SA memories, thresholds, stats counters, and interrupt registers.
- Dependencies: only `linux/bits.h` directly, but the macros implicitly require a local variable named `mcs` in scope because many use GNU statement expressions and reference `mcs->hw->mcs_blks`.
- Integration role: this is the binary-tooling/ABI-critical register contract underneath all visible MCS code. The common and variant C files are thin wrappers over these offsets.
- Risks: the macros are brittle by construction: they are not namespaced by argument list alone, they capture `mcs`, and they embed many hard-coded magic offsets. Any mismatch between `mcs_blks` interpretation and actual silicon would redirect every access to the wrong register bank. Dense offset duplication also makes review difficult.
- Study notes: understanding behavior usually means pairing a helper in `mcs.c` or `mcs_cnf10kb.c` with the corresponding offset macro here. The CN10K-B/CNF10K-B split is encoded directly in the register macros rather than via separate tables.
