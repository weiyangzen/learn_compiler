# Research: sources/bpf-next/arch/powerpc/platforms/85xx/common.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/common.c`
- Purpose/role: common OF device publication and optional CPM2/QE support shared across many 85xx boards.
- Key symbols/deps: `mpc85xx_common_ids`, `mpc85xx_common_publish_devices()`, `mpc85xx_cpm2_pic_init()`, `mpc85xx_qe_par_io_init()`, DT probing for CPM2 PIC and `par_io`.
- Risks/study notes: the allowlist in `mpc85xx_common_ids` is the core integration point for board files; if a device compatible is missing here, it will not be instantiated by the common publisher.
