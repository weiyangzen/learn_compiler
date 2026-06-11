# Research: sources/bpf-next/net/ethtool/Makefile

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/Makefile`
Purpose: build manifest for the ethtool net/core implementation in this subtree. Important configuration: always builds `ioctl.o` and `common.o`; netlink support is gated by `CONFIG_ETHTOOL_NETLINK`, and `ethtool_nl.o` is composed from a long list of request-handler objects (`bitset.o`, `channels.o`, `cmis_fw_update.o`, `pse-pd.o`, etc.). Integration role: this file defines which handlers participate in the generic-netlink ethtool frontend and therefore what functionality exists in a given kernel build. Study note: adding a new netlink feature generally requires both a new source file and inclusion in `ethtool_nl-y`.
