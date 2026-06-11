# Research: sources/bpf-next/drivers/soc/fsl/qe/qe.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe.c`
- Core QE global support: discovers and maps the QE block, issues QE commands, resets the engine, initializes MURAM/SDMA/SNUM state, provides BRG clock programming, parses QE clock source strings, uploads QE firmware/microcode, and exposes firmware metadata.
- Important symbols are global `qe_immr`, command path `qe_issue_cmd()`, reset flow `qe_reset()`, BRG support `qe_get_brg_clk()`/`qe_setbrg()`, SNUM allocation (`qe_snums_init`, `qe_get_snum`, `qe_put_snum`), SDMA setup, firmware upload/validation (`qe_upload_firmware`, `qe_upload_microcode`), and firmware info discovery from DT.
- Depends on OF/platform infrastructure, QE register definitions from `soc/fsl/qe/*`, CRC32, polling helpers, and MURAM helpers from `qe_common.c`. Integration role is the shared control plane used by multiple QE peripheral drivers.
- Risks/study notes: `qe_issue_cmd()` returns boolean-like success (`ret == 0`) rather than a normal errno, so callers must know that convention. Firmware CRC/length validation is strict and only format version 1 is accepted. Several behaviors are DT-driven fallback paths for legacy bindings, which makes compatibility logic part of the functional surface.
