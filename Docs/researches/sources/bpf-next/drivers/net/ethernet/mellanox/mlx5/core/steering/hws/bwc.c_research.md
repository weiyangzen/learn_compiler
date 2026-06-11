# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.c`
- Purpose: implementation of the backward-compatible matcher/rule layer (“BWC”), including queue assignment, matcher creation/destruction, action-template extension, resize/rehash, and synchronous rule create/update/delete flows.
- Matcher lifecycle: `mlx5hws_bwc_matcher_create()` decides between simple and complex matchers; `mlx5hws_bwc_matcher_create_simple()` allocates per-BWC-queue rule lists, creates an initial dummy action template, a match template, and an HWS matcher configured for hash-based insertion/distribution and resizing.
- Rule lifecycle: `mlx5hws_bwc_rule_create()` allocates a wrapper, computes skip_rx/skip_tx, chooses a random BWC queue, then inserts via simple or complex path. Delete/update similarly route by matcher type, with synchronous queue polling after HW operations.
- Resize logic: rule counts are tracked separately for RX/TX. Crossing `MLX5HWS_BWC_MATCHER_REHASH_PERCENT_TH` sets `rehash_required`, and insertion/delete paths may temporarily drop one queue lock, acquire all BWC queue locks, and rebuild the matcher via `hws_bwc_matcher_move()`.
- Action-template extension: `hws_bwc_matcher_find_at()` and `hws_bwc_matcher_extend_at()` lazily add matcher ATs based on actual rule action sequences. This lets one matcher host heterogeneous action lists up to `MLX5HWS_MATCHER_MAX_AT`.
- Dependencies/integration: relies heavily on HWS matcher/rule/action-template APIs, send queue polling/flush, context BWC queue locks, atomic counters, and complex-matcher helpers from `bwc_complex.c`.
- Risks: lock choreography is delicate; several paths unlock one queue, lock all queues, then relock the original queue. Rehash errors are only partially recoverable; code explicitly chooses forward progress over rollback. There is also a small logging bug in `mlx5hws_bwc_rule_create_simple()` where AT lookup failure logs `ret` although `at_idx` is the failing value.
- Study notes: this file is the operational core of BWC. Follow `hws_bwc_rule_cnt_inc_with_rehash()`, `hws_bwc_matcher_rehash_size()`, and `mlx5hws_bwc_queue_poll()` first; they explain most runtime behavior.
