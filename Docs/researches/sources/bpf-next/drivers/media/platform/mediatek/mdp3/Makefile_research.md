# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/Makefile

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/Makefile`
- Purpose: build recipe for `mtk-mdp3`.
- Important configuration: links cfg/core/vpu/regs/m2m/comp/cmdq objects into one module.
- Dependencies: no extra include path hacks are visible here.
- Integration role: packages the newer command-queue-driven stack.
- Risks: object split suggests tight cross-file coupling; missing any one source would break the module.
- Study notes: compared with legacy MDP, `cmdq` and richer platform cfg are first-class pieces.
