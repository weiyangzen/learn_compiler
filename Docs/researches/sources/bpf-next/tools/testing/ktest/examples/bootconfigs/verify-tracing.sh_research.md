# Research: sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-tracing.sh

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-tracing.sh`
- Purpose: verify a broader tracing bootconfig example with global and per-instance settings.
- Important symbols: helper functions, checks for tracer/options/buffer size/snapshot/global clock, multiple event enables, per-instance enablement, and proc sysctls.
- Dependencies: tracing fs plus `/proc/sys/kernel/*` knobs.
- Integration role: regression script for validating bootconfig-driven tracing state.
- Risks: mixes tracing fs and procfs checks; exact strings like selected trace clock are environment-sensitive.
- Study notes: covers both global tracing configuration and named instance configuration, which is useful for bootconfig feature coverage.
