# Research: sources/bpf-next/drivers/crypto/caam/error.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/error.c`
- Purpose: CAAM error decoding and optional scatterlist dump support, plus storage/export of global driver state bits `caam_little_end`, `caam_imx`, and `caam_ptr_sz`.
- Important symbols: `caam_dump_sg()` under `DEBUG`, error text tables for descriptor/QI/CHA/RNG errors, per-source reporters (`report_ccb_status`, `report_deco_status`, `report_qi_status`), and `caam_strstatus()` dispatcher keyed by `JRSTA_SSRC_SHIFT`.
- Dependencies: register/status definitions from `regs.h`, descriptor constants from `desc.h`, kernel logging APIs, and scatterlist/highmem helpers.
- Integration role: shared error translation service used by JR/QI consumers, RNG code, and key-generation callbacks to turn raw status words into logs and errno-style return codes.
- Risks: some status sources remain unimplemented (`jump`, `jr`, `condition code`) and log generic placeholders. `caam_strstatus()` always returns `-EINVAL` for most decoded errors except specific ICV failures, so callers lose some status granularity.
- Study notes: this file also owns the runtime globals that descriptor construction depends on, making it more central than the name suggests.
