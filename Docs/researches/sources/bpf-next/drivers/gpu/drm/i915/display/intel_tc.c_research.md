# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.c

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tc.c`
- Purpose: manages USB Type-C display PHY ownership/mode transitions for TC ports, including legacy, DP-alt, and TBT-alt handling across multiple Intel platform families.
- Important symbols: `struct intel_tc_port`, `struct intel_tc_phy_ops`, mode enum `tc_port_mode`, platform-specific ops tables (`icl_tc_phy_ops`, `tgl_tc_phy_ops`, `adlp_tc_phy_ops`, `xelpdp_tc_phy_ops`), and public lifecycle/locking helpers like `intel_tc_port_init_mode()`, `intel_tc_port_lock()`, `intel_tc_port_get_link()`, `intel_tc_port_put_link()`, and `intel_tc_port_link_reset()`.
- Core logic: abstracts platform differences behind `phy_ops`; determines live mode from HPD/FIA/TCSS state, acquires/relinquishes PHY ownership, blocks/unblocks TC-cold power, tracks pin assignment and max lane count, and keeps a reference-counted “link held” model so idle PHYs can be disconnected later by delayed work.
- Dependencies: display power domains, HPD/interrupt registers, DDI buffer control, DP/MST helpers, modeset locking, workqueues, and many platform register headers (`cx0`, `dkl`, `mg`, TCSS/FIA-related regs).
- Integration role: central coordination layer for all Type-C display outputs. Other display code asks it whether a TC port is connected/usable, what lane count it supports, and when PHY ownership must be acquired or reset.
- Risks: concurrency is nontrivial: `tc->lock`, power-domain wakerefs, delayed disconnect work, and delayed link-reset work all interact. Platform behavior differs materially for readiness/ownership and “default mode” semantics. Error handling often falls back to default mode or delayed recovery, which can hide root cause if not traced carefully.
- Study notes: start with `intel_tc_port_init()` to see platform dispatch, then read the generic flow (`tc_phy_get_current_mode()`, `tc_phy_connect()`, `intel_tc_port_update_mode()`), and only after that dive into one platform’s `phy_ops`. The public lock/get_link/put_link API explains how the rest of the driver is expected to hold the PHY stable.
