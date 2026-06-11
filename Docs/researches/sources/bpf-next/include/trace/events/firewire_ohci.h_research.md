# Research: sources/bpf-next/include/trace/events/firewire_ohci.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/firewire_ohci.h`
- Purpose: FireWire OHCI controller-specific tracepoints for IRQ event bits and self-ID receive completion decoding.
- Important symbols/config: `irqs` prints decoded OHCI1394 interrupt causes; `self_id_complete` interprets OHCI self-ID count register, generation, timestamp, and captured packet data via local bitfield macros.
- Dependencies/integration: relies on controller-specific constants/helpers expected from `drivers/firewire/ohci.c`; uses endianness fixup path `cond_le32_to_cpu(..., has_be_header_quirk)` for hardware quirks.
- Risks/study notes: highly hardware-coupled; trace correctness depends on register layout macros and self-ID buffer sizing helper `ohci1394_self_id_count_get_size()`. Study how controller-level self-ID framing feeds the higher-level `firewire.h` topology traces.
