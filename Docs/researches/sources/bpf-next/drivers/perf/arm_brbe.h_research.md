# Research: sources/bpf-next/drivers/perf/arm_brbe.h

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_brbe.h`
- Purpose: public interface for the BRBE helper used by arm64 PMU code.
- Important symbols/configuration: prototypes for probe/enable/disable/invalidate/record-count/filter validation/readout; `#ifdef CONFIG_ARM64_BRBE` provides real declarations versus stubbed fallbacks.
- Dependencies/integration: included by Arm PMU code that wants optional BRBE support; stubbed helpers preserve callers when BRBE is disabled in Kconfig.
- Risks/constraints: fallback `brbe_branch_attr_valid()` warns if called with branch-stack events but always returns `false`; callers must tolerate no-op enable/disable/read paths when the feature is absent.
- Study notes: this header defines the feature boundary cleanly; the actual ABI and filtering behavior live in `arm_brbe.c`.
