# Research: sources/bpf-next/include/linux/comedi/comedi_8254.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_8254.h`
- Purpose: generic COMEDI support for 8254 timer/counter chips.
- Important symbols/configuration: oscillator-base constants, register map/control-word macros, `struct comedi_8254` state (I/O callback, access width, divisors, source selection, busy flags, optional `insn_config` hook), and helper APIs for mode/load/read/write, pacer control, divisor calculation, and subdevice init/allocation.
- Dependencies: COMEDI core types plus optional `CONFIG_HAS_IOPORT` for port-mapped allocation.
- Integration role: lets low-level COMEDI drivers reuse common 8254 logic regardless of whether access is IO-port, MMIO, or callback-based.
- Risks: counter semantics are hardware-specific, including zero mapping to `0x10000`; pacing uses cascaded divisors and mutable cached state, so races or stale divisor programming are possible if not serialized.
- Study notes: `iocb` abstraction is the main portability point. This header mixes raw register constants with higher-level pacer helpers.
