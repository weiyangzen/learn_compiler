# Research: sources/bpf-next/drivers/media/platform/nvidia/Makefile

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/Makefile`
Top-level NVIDIA media Makefile. It always descends into `tegra-vde/` via `obj-y += tegra-vde/`, leaving feature gating to the subdirectory Makefile/Kconfig. Integration role: directory plumbing only. Study note: because the subdir is unconditional, build visibility depends on the nested `obj-$(CONFIG_...)` rules.
