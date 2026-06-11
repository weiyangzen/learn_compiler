# Research: sources/bpf-next/crypto/crypto_user.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/crypto_user.c`
- Purpose: netlink userspace control plane for the kernel crypto registry, covering algorithm lookup/reporting, dump iteration, priority updates, template-instance deletion, algorithm autoload/add, and default RNG deletion.
- Important symbols/configuration: `crypto_alg_match()` filters `crypto_alg_list` by type/mask/name; `crypto_report_one()` serializes `crypto_user_alg` plus type-specific report attrs; `crypto_dispatch[]` maps `CRYPTO_MSG_*`; `crypto_msg_min[]` and `crypto_policy[]` define netlink payload expectations; per-net namespace socket is `net->crypto_nlsk`.
- Dependencies/integration: built on core crypto registry globals (`crypto_alg_list`, `crypto_alg_sem`), netlink helpers, capability checks (`CAP_NET_ADMIN`), pernet lifecycle hooks, and algorithm-type specific `report` callbacks from child crypto types.
- Risks/study notes: string inputs are guarded with `null_terminated()`, but behavior differs between exact/non-exact matches; dumps size pessimistically precompute `dump_alloc`; delete/update paths mutate live registry state under `crypto_alg_sem`; study flow from `crypto_user_rcv_msg()` into `crypto_dispatch[]`, then into `crypto_report*()` and `crypto_remove_spawns()`/`crypto_unregister_instance()`.
