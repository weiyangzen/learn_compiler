# Research: sources/bpf-next/arch/powerpc/platforms/83xx/usb_837x.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_837x.c`
- Purpose/role: minimal MPC837x USB bring-up; validates the DR node/PHY type, then programs IMMR clocking and pin mux.
- Key symbols/deps: `mpc837x_usb_cfg()`, DT `"fsl-usb2-dr"`, accepted `phy_type` values `"ulpi"`/`"serial"`, `clrsetbits_be32()` on SCCR/SICRL.
- Risks/study notes: no per-mode controller register programming beyond mux/clock; unsupported or missing DT properties immediately fail.
