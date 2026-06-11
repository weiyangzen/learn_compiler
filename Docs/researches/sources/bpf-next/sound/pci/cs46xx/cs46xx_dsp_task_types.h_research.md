# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_task_types.h

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_task_types.h`
- Purpose: describes the DSP task-tree scheduler data structures used by the SP OS, including minimal save areas, task links, timer data, and full task tree control blocks.
- Important symbols/configuration: `HFG_FIRST_EXECUTE_MODE`, `HFG_CONTEXT_SWITCH_MODE`, stack-size constants (`MAX_*_STACK_SIZE`), and active-count modes (`SLEEP_ACTIVE_INCREMENT`, `STANDARD_ACTIVE_INCREMENT`, `SUSPEND_ACTIVE_INCREMENT`) are scheduler control constants mirrored into DSP memory.
- Key structs: `dsp_hf_save_area` is the minimal hyper-foreground context; `dsp_tree_link` stores sibling/child + code/data pointers; `dsp_task_tree_data` and `dsp_task_tree_context_block` hold activation counters and saved register state; `dsp_task_tree_control_block` aggregates the full scheduler node.
- Dependencies/integration: includes `cs46xx_dsp_scb_types.h` for endian-safe halfword layout; instantiated directly in `dsp_spos.c` to build foreground/background task tree headers in DSP parameter memory.
- Risks: comments admit some stack-size constants “need to be computed properly”; like the SCB types, there are no size assertions, so the code assumes compiler layout matches firmware expectations exactly.
- Study notes: the offsets later named in `dsp_spos.h` (`TCBData`, `TCBContextBlk`, `HFGFlags`) are derived from these structures; the large ASCII diagram at the top is useful for understanding parent/child/sibling traversal.
