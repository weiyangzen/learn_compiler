# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/stress_code_patching.sh

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stress_code_patching.sh`
Shell stress harness for a kernel code-patching/ftrace regression: toggles `current_tracer` between `function` and `nop` for 30 seconds, clearing/checking `dmesg` for `ftrace bug` and preexisting “FUNCTION TRACING IS CORRUPTED”. It depends on mounted `debugfs`, tracing files, and `dmesg`; study note is that exit code `4` is used for selftest skip semantics.
