# Research: sources/bpf-next/samples/bpf/tracex1.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex1.bpf.c`
- Purpose: CO-RE kprobe sample that logs loopback receive packets by hooking `__netif_receive_skb_core*`.
- Key pieces: section `kprobe.multi/__netif_receive_skb_core*` uses `bpf_core_read()` and `BPF_CORE_READ_STR_INTO()` to fetch `skb->dev->name` and `skb->len`; it prints only when the device name starts with `"lo"`.
- Integration/risk/study notes: paired with `tracex1_user.c`; wildcard multi-kprobe section is used to tolerate symbol variants from optimization/inlining; still depends on an unstable kprobe ABI, which the file comments call out explicitly.
