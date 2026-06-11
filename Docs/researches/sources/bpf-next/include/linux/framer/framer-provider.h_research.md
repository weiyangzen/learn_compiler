# Research: sources/bpf-next/include/linux/framer/framer-provider.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/framer/framer-provider.h`
- Purpose: provider-side API for the generic framer subsystem.
- Important symbols:
  - `FRAMER_FLAG_POLL_STATUS`.
  - `struct framer_ops` with init/power/status/config hooks plus `flags` and `owner`.
  - `struct framer_provider` for OF translation/registration.
  - Driver-data helpers `framer_set_drvdata()` / `framer_get_drvdata()`.
  - Creation/destruction and provider registration APIs under `CONFIG_GENERIC_FRAMER`; otherwise `-ENOSYS`/no-op stubs.
- Dependencies: exports, core framer header, device tree phandle args.
- Integration role: used by hardware framer drivers to instantiate a `struct framer` and optionally publish OF lookup for consumers.
- Risks: polling flag shifts responsibility to the core to poll `get_status()`, but only if the provider advertises it correctly. Disabled-config stubs can silently turn a provider into an `ERR_PTR(-ENOSYS)` path.
- Study notes: this complements `framer.h`, which is the consumer/runtime side.
