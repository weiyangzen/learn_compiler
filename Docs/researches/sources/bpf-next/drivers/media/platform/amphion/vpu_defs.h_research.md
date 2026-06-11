# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_defs.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_defs.h`
- Purpose: shared command/message IDs, memory-resource enums, start-code enums, and firmware-facing payload structs/constants.
- Important symbols/config: `VPU_CMD_ID_*`, `VPU_MSG_ID_*`, `MEM_RES_*`, `SCODE_*`, `vpu_enc_pic_info`, `vpu_dec_codec_info`, `vpu_dec_pic_info`, `vpu_fs_info`, bitrate defaults.
- Dependencies/integration: foundational ABI header used by frontends, RPC pack/unpack code, and message dispatch.
- Risks/study notes: these IDs are transport ABI, so renumbering is not local; decoder codec-info packs many firmware fields including constraint bits and plane sizes.
