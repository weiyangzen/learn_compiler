# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_ethtool.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_ethtool.c`
- Purpose: implements a large `ethtool_ops` surface: register dumps, stats strings/data, coalescing, ring/channel reconfiguration, RSS/RXFH, ntuple classification, self-tests, timestamp info/stats, tunables, module EEPROM reads, and MAC/PHY/RMON stats.
- Important symbols/configuration: `fbnic_stat` tables drive string and stat extraction; clone/swap helpers (`fbnic_clone_create`, `fbnic_clone_swap`) enable live reconfiguration without mutating the active object until new resources are ready; RX NFC programming is handled by `fbnic_set_cls_rule_ins()`/`_del()` against action/IP/MAC TCAM state; `fbnic_ethtool_ops` advertises supported coalesce/ring/RSS capabilities.
- Dependencies: core netdev/ethtool APIs, FW mailbox for QSFP reads, register dump/self-test helpers, stats collection (`fbnic_get_hw_stats*`), phylink/MAC hooks, and many TCAM/RSS constants defined elsewhere.
- Integration role: this is the main operational control surface for admins. It translates ethtool models into hardware queues, RSS tables/keys, classifier TCAM entries, and firmware requests.
- Risks: reconfiguration paths are complex and rely on clone allocation plus queue-idle synchronization; failure recovery is carefully staged, but partial state mistakes would be high impact. RX classifier insertion mutates shared IP/MAC TCAM backing objects and currently forbids overwrite, which avoids leaks/conflicts but limits flexibility. Several stats readers assume fields are `u64` at known offsets and cast directly.
- Study notes: the file has three big themes: stats plumbing, live topology/ring changes via clone-and-swap, and classifier/RSS programming. The rule encode/decode paths are the best source for understanding the hardware action TCAM abstraction used by the driver.
