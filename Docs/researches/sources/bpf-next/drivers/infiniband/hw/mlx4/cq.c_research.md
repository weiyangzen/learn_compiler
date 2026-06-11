# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/cq.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/cq.c`
- Purpose: implements mlx4 CQ allocation, user/kernel setup, resize, polling, error decoding, software flush completions, arming, and cleanup.
- Key symbols/deps: `mlx4_ib_create_cq`, `mlx4_ib_create_user_cq`, `mlx4_ib_resize_cq`, `mlx4_ib_poll_cq`, `mlx4_ib_poll_one`, `mlx4_ib_handle_error_cqe`, `mlx4_ib_cq_clean`; depends on mlx4 CQ/MTT/buffer APIs, doorbells, and QP/SRQ lookup.
- Risks/study notes: owner-bit handling and resize sentinel CQEs are central to correctness; the poll path mixes transport-specific completion decoding, proxy/tunnel receive handling, and software-generated flush completions on internal-error state, so this file is the core completion semantics implementation.
