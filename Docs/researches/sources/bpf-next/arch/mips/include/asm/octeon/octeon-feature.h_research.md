# Research: sources/bpf-next/arch/mips/include/asm/octeon/octeon-feature.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon-feature.h`
Purpose: feature-detection layer mapping chip models/fuses to logical capabilities. Important symbols: `enum octeon_feature`, `enum octeon_feature_bits`, `octeon_has_crypto()`, and `octeon_has_feature()` with model/fuse-based cases for PCIe, SRIO, USB, PKND, CN68XX WQE layout, CIU generations, FAU/FPA3, and more.

Dependencies/integration: includes MIO and RNM defs for fuse/register access and relies on `OCTEON_IS_MODEL()` plus `cvmx_read_csr()`. Risks/study notes: some features are pure model checks, others also depend on fuses (`DORM_CRYPTO`), so static assumptions can be wrong on partially disabled silicon.
