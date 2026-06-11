# Research: sources/bpf-next/tools/testing/selftests/net/udpgro_frglist.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgro_frglist.sh`
- Purpose: GRO fraglist benchmark variant using XDP plus tc BPF NAT translation helpers.
- Important symbols/config: enables `rx-gro-list`, attaches `nat6to4.bpf.o` tc filters, then runs `udpgso_bench_rx`/`tx`.
- Dependencies/integration: `xdp_dummy.bpf.o`, `nat6to4.bpf.o`, `tc` clsact/BPF, peer netns veth topology.
- Risks/study notes: contains obvious debug leftovers (`echo` lines), odd duplicated `-t` in `run_tcp`, and hardwired receiver-side `-4`; this script looks more experimental than polished.
