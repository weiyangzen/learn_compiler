# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.h`
- Purpose: declarations for VF mailbox helpers and compile-out stubs when SR-IOV is disabled.
- Important symbols: `ICE_ASYNC_VF_MSG_THRESHOLD` is the abuse threshold; exported APIs cover AQ send, link-speed conversion, E830 mailbox counters, state handler, and snapshot/VF-info initialization.
- Dependencies: `ice_type.h` and `ice_controlq.h`.
- Integration role: the header exposes the mailbox pieces needed by VF management and mailbox interrupt processing without leaking implementation details.
- Risks: the non-IOV stub surface is asymmetric; only a subset of functions are stubbed here, so consumers still need to be in the right config blocks.
- Study notes: compare this header with `ice_vf_lib.h`: mailbox transport and mailbox-abuse tracking are intentionally split from general VF lifecycle code.
