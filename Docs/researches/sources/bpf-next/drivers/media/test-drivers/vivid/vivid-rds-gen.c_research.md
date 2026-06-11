# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-rds-gen.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-rds-gen.c`
Pure RDS content generator. `vivid_rds_generate()` expands high-level station metadata into a repeating 57-group schedule containing PS name groups (0B), radiotext groups (2A), a clock-time group (4A), and filler groups (15B); `vivid_rds_gen_fill()` seeds default PI/PTY/text fields from frequency and RBDS-vs-RDS mode. Dependencies are only time/date helpers and V4L2 RDS block constants, so this file is the radio-side data-plane encoder. Study note: the block layout and timing constants here determine what RX/TX block-I/O clients observe.
