# Research: sources/bpf-next/arch/x86/events/amd/lbr.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/lbr.c`
- Purpose: AMD LBR v2 support for perf branch-stack sampling, including hardware filter setup, raw LBR MSR decoding, and software post-filtering.
- Important symbols:
  - `struct branch_entry`: bitfield view of AMD LBR from/to MSRs, including valid/spec/mispredict bits.
  - `amd_pmu_lbr_read()`: reads all LBR entries from MSRs, decodes speculation/misprediction, sets `cpuc->lbr_stack`, then runs software filtering.
  - `amd_pmu_lbr_setup_filter()`: maps `attr.branch_sample_type` to both x86 generic branch type mask (`reg->reg`) and AMD LBR suppress-mask encoding (`reg->config`).
  - `amd_pmu_lbr_add()/del()/sched_task()/enable_all()/disable_all()`: connect LBR lifetime to perf scheduling and context switches.
- Configuration/interface:
  - `lbr_select_map[]` defines exactly which `PERF_SAMPLE_BRANCH_*` modes are supported; several modes return `-EOPNOTSUPP` (`*_TX`, `CALL_STACK`, `NO_FLAGS`, `NO_CYCLES`).
  - Hardware filter bits are suppressive, so the code XORs supported mask with `LBR_SELECT_MASK`.
- Dependencies/integration:
  - Uses `cpu_hw_events`, `x86_pmu.lbr_nr`, generic branch classification helpers like `branch_type_fused()` / `common_branch_type()`, and MSRs like `MSR_AMD64_LBR_SELECT`.
  - Hooked by the AMD PMU backend into perf core’s branch-stack save path.
- Risks/quirks:
  - Context switches force full LBR reset because entries are not address-space tagged.
  - Software filter may compress entries after hardware collection; raw depth seen by users can be lower than hardware stack depth.
  - Speculation encoding depends on valid/spec bits and explicitly skips reserved=1 entries due to erratum 1452.
- Study notes:
  - Separate the two layers: `setup_filter()` controls collection policy, `read()` + `amd_pmu_lbr_filter()` controls what gets reported.
