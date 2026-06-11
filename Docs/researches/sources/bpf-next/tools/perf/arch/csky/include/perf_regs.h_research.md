# Research: sources/bpf-next/tools/perf/arch/csky/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/csky/include/perf_regs.h`
**Purpose:** C-SKY perf register ABI bridge. **Key symbols/config:** pulls UAPI register enum from `arch/csky/.../perf_regs.h`; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and hardcodes `PERF_SAMPLE_REGS_ABI_32`. **Dependencies/integration:** used by unwind/sample code that needs perf’s register numbering and mask. **Risks/study notes:** ABI is fixed to 32-bit here, so any mixed-width support would need another layer.
