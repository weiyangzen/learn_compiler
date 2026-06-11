# Research: sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes-asm.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes-asm.S`
Assembly probe-target corpus for the KUnit kprobes test. It defines functions exercising arithmetic, direct jumps, indirect jumps, `auipc`, conditional branches, and compressed control-flow instructions when `CONFIG_RISCV_ISA_C` is enabled.

Each function is structured so correct execution returns `KPROBE_TEST_MAGIC`; probe insertion points are exposed as labels collected into `test_kprobes_addresses`, while function entry points are collected into `test_kprobes_functions`. `.option norvc` is used around some instructions to force 32-bit encodings where the test wants exact opcode forms. Integration role is as a controlled ISA surface for validating the simulator/decoder in the kprobes backend.

Risk/study note: the rodata arrays are ABI-like test fixtures; their order must stay aligned with the C test expectations.
