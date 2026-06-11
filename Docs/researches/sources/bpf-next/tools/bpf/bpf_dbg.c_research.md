# Research: sources/bpf-next/tools/bpf/bpf_dbg.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpf_dbg.c`
- Purpose: interactive classic BPF debugger and simulator for stepping packet captures through cBPF programs.
- Important state: global `bpf_image`, register history (`bpf_regs`, `bpf_curr`), breakpoint table, and mmap’d pcap file tracking. `struct bpf_regs` models A/X/M scratch memory, return value/state, and PC.
- Important execution paths: `cmd_load_bpf()` parses tcpdump-style decimal instruction blobs; `bpf_runnable()` validates kernel acceptance with `SO_ATTACH_FILTER`; `bpf_single_step()` interprets many cBPF opcodes directly; `cmd_run`, `cmd_step`, `cmd_breakpoint`, and `cmd_select` operate over pcap packets.
- UI dependencies: GNU readline/history for shell interaction and completion; pcap parsing is manual via local `pcap_*` structs, assuming classic host-endian tcpdump magic `0xa1b2c3d4`.
- Integration role: developer aid for validating and inspecting cBPF behavior outside the kernel fast path.
- Risks/study notes: emulator coverage is intentionally incomplete for unsupported opcodes/extensions; `BPF_LDX_W | BPF_LEN` appears to assign `A` instead of `X`, which is worth double-checking; pcap parsing is simplistic and rejects alternate-endian/pcapng formats.
