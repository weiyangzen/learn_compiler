# Research: sources/bpf-next/drivers/of/Makefile

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/Makefile`
Build wiring for the OF subsystem. Core objects are always `base.o cpu.o device.o module.o platform.o property.o`, with optional objects gated by config symbols such as `CONFIG_OF_DYNAMIC`, `CONFIG_OF_FLATTREE`, `CONFIG_OF_RESERVED_MEM`, and test targets like `of_test.o` and `overlay-test.o`; `overlay-test-y` shows the DT overlay test is a multi-object composite. Integration role is straightforward: this file is the map from Kconfig symbols to compiled OF implementation units.
