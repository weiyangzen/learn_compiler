# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.c`
Gen4 VSPX/ISP-facing path that repurposes VSP1 as a single-shot transport engine: it creates a dedicated pipeline (`RPF0 -> IIF -> WPF0`), exports ISP helper symbols, maps ISP fourccs onto VSP1-compatible stand-ins, prepares/runs display-list jobs, and handles frame-end completion. Main risks are visible and hardware-driven: RAW/config buffers are encoded through surrogate V4L2 formats, ConfigDMA rejects `<= 16` pairs due to a documented HW bug, and the implementation is intentionally hardwired to one pipeline topology.
