# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc5.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc5.c`
- Supplies the RC-5 decoder profile for the ImgTec hardware engine.
- `img_ir_rc5_scancode()` compensates for a documented decoder quirk by shifting `raw >>= 2`, extracts start/toggle/address/command fields, and emits `RC_PROTO_RC5`; filtering is explicitly unsupported (`-EINVAL`).
- The exported `img_ir_rc5` uses the secondary decoder path (`decodend2`, `bitoriend2`) with biphase timing and fixed 14-bit frame length.
- Risk/study point: lack of hardware filter support means rc-core filter requests will fail for RC-5 on this hardware path.
