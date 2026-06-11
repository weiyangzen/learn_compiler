# Research: sources/bpf-next/drivers/comedi/kcomedilib/kcomedilib_main.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/kcomedilib/kcomedilib_main.c`
Kernel-facing Comedi convenience library exposing device open/close and simple DIO/subdevice helpers to other kernel modules. Key logic is the `kcomedilib_to_from` adjacency/count matrix with loop detection in `kcomedilib_set_link_from_to()`, plus exported helpers like `comedi_open_from()`, `comedi_close_from()`, `comedi_dio_config()`, `comedi_dio_bitfield2()`, `comedi_find_subdevice_by_type()`, and `comedi_get_n_channels()`; it depends on core Comedi device lifetime/locking APIs. Integration role is to let kernel modules safely chain Comedi devices without cyclic opens and to issue instruction-style DIO operations under `dev->mutex`. Risks/study notes: `comedi_do_insn()` only supports `INSN_BITS` and `INSN_CONFIG`, busy-state handling is manual, and the loop-checking algorithm assumes the matrix is already acyclic, so any corruption there would undermine safety.
