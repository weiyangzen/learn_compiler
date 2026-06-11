# Research: sources/bpf-next/drivers/crypto/caam/error.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/error.h`
- Purpose: public declarations for CAAM error decoding/dumping and a small hash-classifier helper.
- Important symbols: `caam_strstatus()`, convenience macros `caam_jr_strstatus` and `caam_qi2_strstatus`, `caam_dump_sg()`, and `is_mdha()` for checking whether an algorithm type selects the MDHA class.
- Dependencies: `desc.h` for `OP_ALG_*` constants.
- Integration role: common include for modules that need to log or classify CAAM failures.
- Risks: `CAAM_ERROR_STR_MAX` is declared here but not exercised in the visible subset.
- Study notes: the public API is intentionally small; most error knowledge stays private in `error.c`.
