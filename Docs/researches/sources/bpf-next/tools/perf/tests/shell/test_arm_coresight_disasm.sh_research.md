# Research: sources/bpf-next/tools/perf/tests/shell/test_arm_coresight_disasm.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_arm_coresight_disasm.sh`
Regression for the Python Arm CoreSight disassembly script. It records kernel and userspace ETM data, runs `scripts/python/arm-cs-trace-disasm.py` through `perf script`, and checks the output contains plausible branch mnemonics rather than decode failures. Dependencies are `cs_etm` support, the in-tree Python script, and optionally `/proc/kcore` for kernel decode. Integration role is decode-pipeline validation spanning trace decode, range reconstruction, and objdump integration. Study note: the test is specifically guarding against reversed instruction ranges causing disassembler failures.
