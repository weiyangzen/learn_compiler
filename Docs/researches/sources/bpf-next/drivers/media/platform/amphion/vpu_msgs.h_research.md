# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.h`
- Purpose: declares ISR and workqueue entry points for message handling.
- Important symbols/config: `vpu_isr`, `vpu_inst_run_work`, `vpu_msg_run_work`, `vpu_msg_delayed_work`.
- Dependencies/integration: used by mailbox RX and core/instance workqueue setup.
- Risks/study notes: no policy here; behavior lives entirely in `vpu_msgs.c`.
