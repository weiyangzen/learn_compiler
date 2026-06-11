# Research: sources/bpf-next/drivers/crypto/intel/qat/Makefile

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/Makefile`
Purpose: top-level build rules for the QAT driver family.

Important symbols/configuration:
- Adds `-I$(src)/qat_common` to all subdir compilation.
- Builds `qat_common/` for base support and per-device directories for each enabled SKU/VF.

Dependencies:
- Controlled by the Kconfig symbols in the parent file.

Integration role:
- Assembles the multi-directory QAT driver tree.

Risks:
- Include-path injection means subdirectories rely on shared headers from `qat_common`.

Study notes:
- `CONFIG_CRYPTO_DEV_QAT` alone only brings in `qat_common`; actual hardware support comes from the per-device symbols.
