# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_load_bytes.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_load_bytes.c`
- Purpose: tests `bpf_skb_load_bytes`-style offset validation via a skeleton-controlled BPF program.
- Important symbols/configuration: writes `skel->bss->load_offset`, runs `skb_process`, and checks `test_result` for invalid offset `-1` (`-EFAULT`) versus valid offset `10` (`0`).
- Dependencies: `skb_load_bytes.skel.h`, `pkt_v4`, test-run APIs, and a zeroed `__sk_buff` context.
- Integration role: tight userspace wrapper around a BPF program whose behavior is parameterized through BSS rather than separate programs.
- Risks: only two offsets are tested, so boundary coverage is limited.
- Study notes: this is a clean example of using skeleton BSS as a test control channel.
