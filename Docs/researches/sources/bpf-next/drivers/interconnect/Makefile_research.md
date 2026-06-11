# Research: sources/bpf-next/drivers/interconnect/Makefile

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/interconnect/Makefile`
- Purpose: build rules for the interconnect subsystem.
- Important symbols/config: `icc-core-objs := core.o bulk.o debugfs-client.o`; `obj-$(CONFIG_INTERCONNECT)` builds `icc-core.o`; vendor directories are tied to their `CONFIG_INTERCONNECT_*` symbols; `icc-clk.o` and `icc-kunit.o` are optional add-ons.
- Dependencies: the `core.o` compile gets `-I$(src)` through `CFLAGS_core.o`.
- Integration role: this is the concrete mapping from Kconfig selections to built objects and subdirectories.
- Risks/study notes: the file makes it clear the generic core is multi-object and always built as one aggregate `icc-core.o`; no other test or debug objects are visible beyond `debugfs-client.o` and the optional KUnit target.
