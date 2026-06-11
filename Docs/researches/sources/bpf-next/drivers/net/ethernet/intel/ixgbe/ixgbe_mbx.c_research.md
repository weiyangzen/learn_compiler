# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.c

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.c`
- Purpose: PF-side mailbox transport for SR-IOV/VF communication. It exposes generic wrappers (`ixgbe_read_mbx`, `ixgbe_write_mbx`, `ixgbe_check_for_*`) over `hw->mbx.ops`, plus the default PF implementation in `mbx_ops_generic`.
- Important symbols: polling helpers `ixgbe_poll_for_msg`/`ixgbe_poll_for_ack`; posted operations `ixgbe_read_posted_mbx`/`ixgbe_write_posted_mbx`; PF/VF interrupt-bit handling via `ixgbe_check_for_bit_pf`; PF mailbox lock path `ixgbe_obtain_mbx_lock_pf`; concrete PF accessors `ixgbe_{read,write}_mbx_pf`; stats fields under `hw->mbx.stats`.
- Dependencies/config: hard-wired to MMIO register macros such as `IXGBE_PFMAILBOX`, `IXGBE_PFMBMEM`, `IXGBE_MBVFICR`, `IXGBE_VFLRE/C`; gated PF init by `CONFIG_PCI_IOV`; behavior varies by `hw->mac.type` in reset detection.
- Integration role: this is the low-level transport used by SR-IOV control flow in PF code. `mbx_ops_generic` is the dispatch table other code installs into `hw->mbx.ops`.
- Risks: polling loops busy-wait with `udelay`; timeouts return `-EIO` without finer diagnostics; `ixgbe_check_for_rst_pf` writes `IXGBE_VFLREC` even when reading `IXGBE_VFLRE` on 82599, so register-family correctness matters; mailbox locking is minimal and assumes register ownership bits are authoritative.
- Study notes: read this alongside the mailbox protocol constants in `ixgbe_mbx.h` and the VF message handler flow in `ixgbe_sriov.c`; the key mental model is “ops table + PF register implementation + optional posted wait”.
