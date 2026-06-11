# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptpf_ucode.c`
- Purpose: PF microcode loading, tar archive parsing, engine-group reservation/mirroring, sysfs control, and core attach/detach.
- Important symbols: `load_tar_archive`, `ucode_load`, `create_engine_group`, `delete_engine_group`, `otx_cpt_try_create_default_eng_grps`, `otx_cpt_init_eng_grps`, `otx_cpt_cleanup_eng_grps`.
- Dependencies: firmware loader, bitmap helpers, DMA-coherent allocation, engine-group structs from `otx_cptpf_ucode.h`, and PF MMIO register definitions.
- Integration role: owns the software model of engine groups and programs hardware registers for ucode base, group membership, and enabled cores.
- Risks: very stateful mirroring/reference-count logic; several paths depend on `eng_ref_cnt` and bitmap correctness; tar parsing trusts POSIX header fields after basic bounds checks; visible logic in `find_mirrored_eng_grp()` appears suspicious because it skips groups when `ucode[0].type` is nonzero, which may defeat intended mirroring.
- Study notes: sysfs `ucode_load` is the operator interface; default kernel-crypto groups are created from `cpt8x-mc.tar` on first VF enable attempt.
