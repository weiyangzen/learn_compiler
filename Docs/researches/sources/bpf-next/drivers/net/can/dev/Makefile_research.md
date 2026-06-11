# Research: sources/bpf-next/drivers/net/can/dev/Makefile

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/Makefile`
Kbuild file for the generic CAN device mid-layer. It always builds `skb.o` and conditionally adds bittiming, netlink, length, and RX offload support depending on CAN configuration symbols. Integration role is to define the core object composition behind `can-dev.o`. Study note: this file shows which subsystems are optional versus fundamental.
