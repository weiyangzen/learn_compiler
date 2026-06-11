# Research: sources/bpf-next/include/dt-bindings/clock/sophgo,cv1800.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sophgo,cv1800.h`
CV1800 is a single flat Sophgo clock namespace spanning PLLs, storage, Ethernet, audio, VIP/video, codec, CPU, and debug clocks. There are no count or reset macros, so the header is purely a clock-specifier ABI; the main risk is maintenance in a wide flat list with many subsystem-local names, especially around VIP/video blocks.
