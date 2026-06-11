# Research: sources/bpf-next/include/uapi/linux/bpqether.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/bpqether.h`
UAPI for the legacy BPQETHER pseudo-device, primarily ioctl numbers and argument structs. Important pieces are `SIOCSBPQETHADDR`, `SIOCGBPQETHPARAM`, `SIOCSBPQETHPARAM`, `struct bpq_ethaddr`, and `struct bpq_req`; several fields are explicitly marked unused, signaling ABI baggage rather than active semantics. It depends on `linux/if_ether.h` for `ETH_ALEN` and piggybacks on socket ioctl numbering. Risk is treating comments as active functionality: the options interface is described as not implemented, so only the ABI shape is reliable here.
