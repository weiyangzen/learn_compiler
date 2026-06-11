# Research: sources/bpf-next/drivers/comedi/drivers/ssv_dnp.c

Source group: `group-001212-3973bc61602b`
Grouped report: `Docs/researches/groups/group-001212-3973bc61602b_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ssv_dnp.c`
Purpose: Very small Comedi DIO driver for SSV DIL/Net-PC embedded systems, using chipset setup/data registers rather than a dedicated DAQ device.

Important symbols/configuration: `CSCIR`/`CSCDR` are the index/data ports; `PAMR/PBMR/PCMR` are mode registers; `PADR/PBDR/PCDR` are data registers. `dnp_dio_insn_bits()` handles the port-C bit remapping; `dnp_dio_insn_config()` updates mode bits per channel; attach/detach force all ports back to input mode.

Dependencies: Comedi core and raw port I/O only. No resource allocation is needed because the ports are assumed permanently reserved by platform hardware.

Integration role: Exposes a single 20-channel DIO subdevice. Port A and B map directly; port C uses only high nibble data bits, with mode bits interleaved in a nontrivial way.

Risks: Port C encoding is easy to misunderstand; comments explain that only certain PCMR bits must be touched and that data bits 0..3 correspond to PCDR bits 4..7. Because the driver does not request I/O ports, it relies on platform conventions remaining true.

Study notes: This is a good example of adapting awkward embedded GPIO register layouts into Comedi’s generic `insn_bits`/`insn_config` model.
