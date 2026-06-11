# Research: sources/bpf-next/drivers/s390/crypto/pkey_base.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_base.c`
- Purpose: protected-key core module providing debug setup, handler registration/dispatch, module autoload requests, and module init/exit.
- Important symbols: RCU-protected `handler_list`; `pkey_handler_register`/`unregister`; selector helpers `pkey_handler_get_keybased` and `pkey_handler_get_keytypebased`; dispatcher wrappers like `pkey_handler_key_to_protkey`, `pkey_handler_gen_key`, `pkey_handler_verify_key`.
- Dependencies: module/RCU/list infrastructure, CPU feature gating (`module_cpu_feature_match` with `S390_CPU_FEATURE_MSA`), and the misc-device API layer in `pkey_api.c`.
- Integration role: plugin architecture for provider-specific handlers (`pkey_cca`, `pkey_ep11`, etc.); `pkey_api.c` depends on these wrappers instead of linking directly to providers.
- Risks: module refcounting is subtle because lookups happen under RCU and handlers are temporarily pinned; slowpath dispatch tries up to 10 handlers, so handler ordering and duplicate capability overlap matter; exit path only deregisters the misc API, not the debug object.
- Study notes: this is the extensibility seam of the pkey subsystem; understanding it clarifies why handlers are split into separate modules.
