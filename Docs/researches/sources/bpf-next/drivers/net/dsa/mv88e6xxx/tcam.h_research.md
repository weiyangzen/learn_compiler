# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcam.h`
- **Purpose:** TCAM public API and helper macros for match-key construction.
- **Key symbols:** `PAGE0_MATCH_SIZE`, `PAGE1_MATCH_SIZE`, DPV mode constants, `mv88e6xxx_tcam_match_set()` and `__mv88e6xxx_tcam_match_set()` for byte-range match programming.
- **Dependencies/integration:** Assumes `struct mv88e6xxx_tcam_key` / `entry` are defined elsewhere in `chip.h`; exported ops objects for 6390/6393.
- **Risks:** `mv88e6xxx_tcam_match_set()` relies on `TCAM_MATCH_SIZE` being correct at compile time; misuse of offsets silently corrupts key layout without the macro’s bounds check.
- **Study notes:** The macro is the key convenience layer used by flower parsing.
