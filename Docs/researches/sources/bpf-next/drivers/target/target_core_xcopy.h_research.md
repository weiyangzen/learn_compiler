# Research: sources/bpf-next/drivers/target/target_core_xcopy.h

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/target_core_xcopy.h`
- Purpose: declares XCOPY constants, the `struct xcopy_op` state object, RECEIVE COPY RESULTS capability constants, and exported entry points.
- Important symbols/config: fixed descriptor sizes (`XCOPY_HDR_LEN`, `XCOPY_TARGET_DESC_LEN`, `XCOPY_SEGMENT_DESC_LEN`), max transfer size (`XCOPY_MAX_BYTES`), origin enum (`XCOL_SOURCE_RECV_OP`, `XCOL_DEST_RECV_OP`), and RCR capability constants such as `RCR_OP_MAX_DESC_LIST_LEN`.
- Dependencies: includes target core base types and exposes APIs consumed by target core and `target_core_xcopy.c`.
- Integration role: defines the ABI and limits used by XCOPY parser/executor code.
- Risks: these constants directly shape protocol validation and buffer sizing; changing them would affect protocol compliance and workqueue chunking behavior.
- Study notes: `xcopy_op` mixes parsed protocol data with runtime scratch state (`xop_data_sg`, `xop_work`), so it is both parser output and execution context.
