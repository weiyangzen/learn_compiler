# Research: sources/bpf-next/drivers/hwtracing/intel_th/gth.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/gth.h`
- Register/bitfield definitions for GTH, TSCU, and CTS blocks plus output-parameter enum used by GTH sysfs plumbing.
- Important symbols: `enum intel_th_output_parm`, `REG_GTH_*`, `REG_CTS_*`, wait-loop constants, CTS/TSCU bits.
- Study note: this is the ABI map for `gth.c`; understanding `TH_OUTPUT_PARM(port/reset/flush/smcfreq)` is key to decoding sysfs behavior.
