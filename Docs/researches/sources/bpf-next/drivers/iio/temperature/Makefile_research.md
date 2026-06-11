# Research: sources/bpf-next/drivers/iio/temperature/Makefile

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/temperature/Makefile`
- Purpose: build glue for temperature IIO drivers.
- Important symbols/config: object mappings for each `CONFIG_*` symbol; notable lines include `obj-$(CONFIG_MLX90632) += mlx90632.o` and `obj-$(CONFIG_MLX90632) += mlx90635.o`.
- Dependencies/integration: directly ties Kconfig selections to driver objects.
- Risks/study notes: `mlx90635.o` is gated by `CONFIG_MLX90632` rather than `CONFIG_MLX90635`, which is likely intentional or a visible configuration coupling, but worth verifying elsewhere because it is surprising from this file alone.
