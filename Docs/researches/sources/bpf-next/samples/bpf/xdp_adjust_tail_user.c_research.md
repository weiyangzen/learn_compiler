# Research: sources/bpf-next/samples/bpf/xdp_adjust_tail_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_adjust_tail_user.c`
- Purpose: loader for the XDP “packet too big” sample, optionally overriding max packet size and periodically printing the generated-ICMP counter.
- Key pieces: parses interface/mode/force/timeout/packet-size options, loads `argv[0]_kern.o`, optionally writes the global `.data` variable through map name `xdp_adju.data`, attaches the first program as XDP, queries/stashes `prog_id`, and polls `icmpcnt`.
- Integration/risk/study notes: detach-on-exit is guarded by checking the current attached program ID; the `.data` map name is loader-generated and therefore a naming dependency worth studying if the object or toolchain changes; stats polling assumes key `0` exists in `icmpcnt`.
