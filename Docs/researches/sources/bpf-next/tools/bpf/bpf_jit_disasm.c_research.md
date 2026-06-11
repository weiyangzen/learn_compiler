# Research: sources/bpf-next/tools/bpf/bpf_jit_disasm.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpf_jit_disasm.c`
- Purpose: extracts the most recent kernel BPF JIT image from kernel logs or a saved log file and disassembles it via libbfd/opcodes, or writes the raw image to disk.
- Important symbols/functions: `get_last_jit_image()` regex-scans logs for `flen=... proglen=... pass=... image=...`, then parses subsequent `JIT code` hex dumps into a byte buffer; `get_asm_insns()` opens the current executable with BFD to pick target arch/mach and disassemble bytes.
- Dependencies: libbfd, libopcodes, regex, `klogctl()` for kernel log access, and `tools/dis-asm-compat.h` compatibility helpers.
- Integration role: complements kernel JIT debugging when `/proc/sys/net/core/bpf_jit_enable=2` emits native code dumps.
- Risks/study notes: log parsing is format-fragile and assumes current kernel printk conventions; uses `assert()` heavily, so malformed environments can abort rather than fail gracefully; only the “last” matched JIT image is processed.
