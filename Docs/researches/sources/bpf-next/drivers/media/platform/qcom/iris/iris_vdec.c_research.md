# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.c`
Implements decoder instance initialization, format enumeration/try/set, event subscription, source-change signaling, stream-on sequences, qbuf handling, and decoder START/STOP commands. Key symbols are the supported input/output format tables, default format initialization, `iris_vdec_streamon_input/output()` internal-buffer setup flow, and drain/DRC resume logic in `iris_vdec_start_cmd()`. Integration role is the decoder-specific half of the mem2mem API; study risks are unchecked `kzalloc_obj()` results in `iris_vdec_inst_init()`, capture format being derived from input before real bitstream parsing, and many operations assuming helper functions from unseen files succeed atomically.
