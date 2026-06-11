# Research: sources/bpf-next/drivers/input/misc/Makefile

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/Makefile`
Kernel build mapping from Kconfig symbols to object files. Relevant lines here bind `CONFIG_INPUT_88PM860X_ONKEY`, `CONFIG_INPUT_88PM80X_ONKEY`, `CONFIG_INPUT_88PM886_ONKEY`, `CONFIG_INPUT_AB8500_PONKEY`, and `CONFIG_INPUT_AD714X_{I2C,SPI}` to their respective `.o` files. It is pure build integration, but it also confirms module/object naming conventions used by the source files.
