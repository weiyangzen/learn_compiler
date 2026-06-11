# Research: sources/bpf-next/drivers/scsi/arm/Makefile

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/Makefile`
Build recipe for ARM SCSI drivers. It defines multi-object modules and shared object reuse across Acorn-family drivers.

Important symbols/configuration:
- `acornscsi_mod-objs := acornscsi.o acornscsi-io.o` makes the Acorn driver partly C, partly ARM assembly.
- Several drivers share `fas216.o queue.o msgqueue.o`, indicating a common queue/message infrastructure and a shared FAS216 controller implementation.
- `obj-$(CONFIG_...)` entries match the Kconfig symbols one-for-one.

Dependencies and integration role:
- Ties Kconfig choices to concrete objects.
- Shows that `queue.o` and `msgqueue.o` are common infrastructure beyond `acornscsi`.

Risks:
- Assembly object inclusion for `acornscsi` is architecture/toolchain sensitive.
- Shared support objects mean behavioral changes in `queue.o`/`msgqueue.o` would affect multiple ARM SCSI drivers, not just Acorn.

Study notes:
- Useful for scoping: `acornscsi.c` is not standalone; it depends on queue/message helpers and `acornscsi-io.S`.
