# Research: sources/bpf-next/tools/power/cpupower/debug/i386/intel_gsic.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/i386/intel_gsic.c`
Purpose: query BIOS support for Intel GSIC/SpeedStep SMI calls via real-mode interrupt 0x15.

Important symbols/configuration: uses LRMI, sets `eax=0x0000E980` and `edx=0x47534943`, invokes `LRMI_int(0x15, &r)`, then decodes returned ports/flags if the signature matches.

Dependencies: `lrmi.h` and a system permitting such BIOS interrupt emulation.

Integration role: niche debug tool for old BIOS/SpeedStep interactions.

Risks/study notes: obsolete hardware/firmware assumptions; mostly informative output with no strong error taxonomy.
