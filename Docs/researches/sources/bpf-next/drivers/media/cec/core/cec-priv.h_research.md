# Research: sources/bpf-next/drivers/media/cec/core/cec-priv.h

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-priv.h`
- Purpose: small internal header exposing shared adapter-core helpers/prototypes.
- Important symbols: logging macro `dprintk`, guarded adapter op wrappers `call_op`/`call_void_op`, `to_cec_adapter`, `msg_is_raw`, and forward declarations for cross-file APIs.
- Dependencies/integration: central include for core `.c` files; wraps adapter op calls to automatically suppress access after devnode unregister.
- Risks/study notes: many core files rely on `call_op` semantics returning `0` when an op is absent or adapter is unregistered; that behavior influences error handling paths.
