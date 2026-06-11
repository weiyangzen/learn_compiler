# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.c`
- Purpose: mailbox transport between VF and PF. It implements polling, posted read/write helpers, VF mailbox lock acquisition, bit-check helpers, and mailbox parameter initialization.
- Important symbols/config: `e1000_poll_for_msg()`, `e1000_poll_for_ack()`, `e1000_{read,write}_posted_mbx()`, `e1000_obtain_mbx_lock_vf()`, `e1000_{read,write}_mbx_vf()`, and `e1000_init_mbx_params_vf()`.
- Dependencies/integration role: uses register macros from `regs.h` and mailbox protocol definitions from `mbx.h`; installed through `hw->mbx.ops` and then used by VF control flows in `vf.c` and `netdev.c`.
- Risks/study notes: timeouts are stateful and once exhausted force later posted operations to fail until reset; mailbox status bits are read-to-clear, so `e1000_read_v2p_mailbox()` caches them in `hw->dev_spec.vf.v2p_mailbox` to avoid losing events; all direct mailbox read/write paths assert `hw->mbx_lock`.
