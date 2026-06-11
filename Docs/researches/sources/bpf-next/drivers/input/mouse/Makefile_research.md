# Research: sources/bpf-next/drivers/input/mouse/Makefile

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/Makefile`
- Purpose: Kbuild wiring for `drivers/input/mouse`, mapping `CONFIG_MOUSE_*` options to objects and defining composite objects for multi-file drivers.
- Important configuration: `psmouse.o` is assembled from `psmouse-base.o synaptics.o focaltech.o` plus protocol-specific add-ons gated by `CONFIG_MOUSE_PS2_*`; `cyapatp.o` aggregates `cyapa.o cyapa_gen3.o cyapa_gen5.o cyapa_gen6.o`; `elan_i2c.o` conditionally pulls `elan_i2c_i2c.o` and/or `elan_i2c_smbus.o`.
- Dependencies/integration: This file is the build-time join point between Kconfig and the driver sources; `alps.o` and `byd.o` are optional extensions under the `psmouse` stack rather than standalone bus drivers.
- Risks/study notes: Composite object structure matters when tracing symbol ownership and init paths; for research, separate “standalone bus driver” files (`appletouch`, `bcm5974`, `cyapa`) from “psmouse protocol modules” (`alps`, `byd`).
