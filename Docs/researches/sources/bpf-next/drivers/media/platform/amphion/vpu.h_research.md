# Research: sources/bpf-next/drivers/media/platform/amphion/vpu.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu.h`
- Purpose: central public header for device/core/instance structures, codec and buffer states, per-instance ops, and top-level helpers/macros.
- Important symbols/config: `vpu_dev`, `vpu_core`, `vpu_inst`, `vpu_inst_ops`, `vpu_format`, `vpu_buffer`, `vpu_vb2_buffer`, `enum vpu_codec_state`, and `call_vop`/`call_void_vop`; timeout constants and `VPU_MSG_BUFFER_SIZE` shape runtime behavior.
- Dependencies/integration: sits between platform/core code, mem2mem instances, mailbox/RPC layers, and debugfs; includes V4L2, mailbox, and kfifo types directly.
- Risks/study notes: `VPU_CORE_TYPE_DEC = 0x10` means type is used both as enum and bit-like discriminator; many modules assume `inst->priv` holds codec-specific state matching `type`; the typoed state name `DYAMIC` is ABI-internal but pervasive.
