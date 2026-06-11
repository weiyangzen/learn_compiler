# Research: sources/bpf-next/drivers/hwtracing/coresight/Makefile

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/Makefile`
Build rules for CoreSight objects and submodule composition, plus unusually strict warning flags for this directory. It maps config symbols to composite objects such as `coresight.o`, `coresight-tmc.o`, `coresight-etm3x.o`, `coresight-etm4x.o`, `coresight-cti.o`, and many single-object drivers, and it adds a file-specific define for `coresight-stm.o`. Integration role is central for understanding which translation units form each module. Study note: the Makefile reveals subsystem structure clearly, especially the split between framework core, TMC/ETM multi-object modules, and optional tests/dummy drivers.
