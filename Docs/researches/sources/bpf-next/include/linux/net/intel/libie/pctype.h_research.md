# Research: sources/bpf-next/include/linux/net/intel/libie/pctype.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/libie/pctype.h`
- Purpose: enumerates hardware packet-classifier type IDs used for RSS/hash enable programming and virtchnl communication.
- Important symbols: `enum libie_filter_pctype` values for IPv4/IPv6/FCoE/L2 packet classes.
- Dependencies/integration: intended for code that programs HENA-like registers or exchanges pctype bitmasks with firmware/virtchnl peers.
- Risks/study notes: comments call out gaps/reserved values and hardware support differences for XL710/X710, so consumers must not assume a dense or universally supported enum space.
