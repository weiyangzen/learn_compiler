# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.h`
- Purpose: public hardware-layer declarations for HVA.
- Important symbols: version IDs, `enum hva_hw_cmd_type`, and prototypes for probe/remove/runtime/task-execute helpers.
- Dependencies: includes `hva-mem.h` for `struct hva_buffer`.
- Integration role: lets V4L2/core code invoke hardware execution without exposing register-level details.
- Risks: command enum values are part of hardware ABI; accidental renumbering would break submission.
- Study notes: only `H264_ENC` is used in this subset; the other commands imply broader client-management capability in the IP.
