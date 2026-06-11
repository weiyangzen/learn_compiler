# Research: sources/bpf-next/net/sched/ematch.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/ematch.c`
Purpose: core Extended Match API. It registers ematch kinds, validates netlink-encoded ematch trees, owns module references and private data lifecycle, dumps trees back to netlink, and evaluates ematch expressions with container-based control flow.

Important symbols/configuration: global `ematch_ops` list guarded by `ematch_mod_lock`; `tcf_em_register()`/`tcf_em_unregister()` manage kind registration. `tcf_em_tree_validate()` parses `TCA_EMATCH_TREE_HDR` and `TCA_EMATCH_TREE_LIST`. Special kind `TCF_EM_CONTAINER` stores a forward reference into another sequence. Runtime evaluation uses a fixed local stack sized by `CONFIG_NET_EMATCH_STACK`.

Dependencies: generic netlink attribute parsing, module loader/refcounting, tc ematch helper macros (`TCF_EM_REL_VALID`, `tcf_em_is_*`, `tcf_em_early_end`), and individual ematch modules’ `change/destroy/dump/match` callbacks.

Integration role: classifiers call `tcf_em_tree_validate()` during configuration, stash the produced tree, use `__tcf_em_tree_match()` in the fast path, and later call `tcf_em_tree_destroy()`/`tcf_em_tree_dump()` for cleanup and ABI exposure. The file is the contract point all `em_*` modules plug into.

Risks: validation must prevent loops and invalid references; module autoload can force `-EAGAIN` replay after dropping RTNL; stack depth at runtime is bounded and overflow produces a rate-limited warning plus failure.

Study notes: the file’s opening comment explains the tree encoding and control-flow model. The most important functions are `tcf_em_validate()`, `tcf_em_tree_validate()`, `tcf_em_tree_destroy()`, and `__tcf_em_tree_match()`.
