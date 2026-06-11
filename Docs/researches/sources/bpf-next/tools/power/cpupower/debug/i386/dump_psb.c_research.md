# Research: sources/bpf-next/tools/power/cpupower/debug/i386/dump_psb.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/i386/dump_psb.c`
Purpose: scan BIOS memory for AMD PowerNow PSB/PST tables and decode supported states.

Important symbols/configuration: mmaps `/dev/mem` from `0xc0000` to `0x100000`; looks for signature `"AMDK7PNOW!"`; decodes `psb_header`, `pst_header`, FID-to-multiplier and VID-to-voltage tables; options include `--numpst` and `--relevant`.

Dependencies: root access to `/dev/mem`, `mmap`, getopt_long.

Integration role: low-level firmware inspection tool for older AMD cpufreq platforms.

Risks/study notes: directly scans physical BIOS memory; parser trusts packed structures from firmware; option table marks `numpst` as `no_argument` despite code expecting an argument.
