# Research: sources/bpf-next/tools/usb/Makefile

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/usb/Makefile`
- Purpose: build/install rules for USB user-space tools under `tools/usb`.
- Important symbols/config: includes shared kernel-tools make fragments, disables built-in rules (`MAKEFLAGS += -r`), sets `CFLAGS`/`LDFLAGS`, and builds two targets: `testusb` and `ffs-test` via generated `*-in.o` objects from sub-builds.
- Dependencies/integration: depends on `../scripts/Makefile.include` and `$(srctree)/tools/build/Makefile.include`; uses `OUTPUT` staging convention shared by kernel tools.
- Risks/study notes: clean target deletes all `*.o`, depfiles, and `.cmd` under `OUTPUT` or `.`; target list is fixed here and does not include the `ffs-aio-example` programs, which appear to be standalone examples outside the main build.
