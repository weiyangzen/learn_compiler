# Research: sources/bpf-next/drivers/md/dm-vdo/completion.h

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/completion.h`
- Purpose: exposes the inline completion API used throughout VDO and defines the common control-flow helpers around callbacks, error propagation, and requeueing.
- Important symbols/configuration: `vdo_run_completion`, `vdo_reset_completion`, `vdo_launch_completion`, `vdo_continue_completion`, `vdo_fail_completion`, `vdo_assert_completion_type`, `vdo_set_completion_callback`, `vdo_prepare_completion`, and `vdo_prepare_completion_for_requeue`.
- Dependencies visible here: `status-codes`, `types`, and assertion support; it expects `struct vdo_completion` shape from other headers.
- Integration role: almost every async path in the provided files uses these inline helpers instead of touching completion fields directly.
- Risks: `vdo_run_completion` assumes the caller is already on the correct thread; misuse bypasses the scheduler’s safety model. `vdo_reset_completion` intentionally preserves type/vdo/parent, so reusers must understand what state is and is not cleared.
- Study notes: this header is small but foundational; understanding these helpers makes the callback-heavy code in `block-map.c` and `data-vio.c` much easier to follow.
