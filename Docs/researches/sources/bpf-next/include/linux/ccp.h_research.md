# Research: sources/bpf-next/include/linux/ccp.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/ccp.h`
Purpose: full public request API for AMD CCP crypto offload engines. Important symbols are presence/version/queue APIs, per-engine enums and request structs for AES/XTS/SHA/3DES/RSA/passthru/ECC, the dispatcher enum `ccp_engine`, and `struct ccp_cmd` with backlog/callback semantics. Dependencies include scatterlists, workqueues, lists, and crypto digest/block-size headers; integration role is a binary-ish driver API for higher-level crypto users to enqueue asynchronous hardware operations. Risks/study notes: required fields vary sharply by engine, `ccp_enqueue_cmd()` uses `-EINPROGRESS`/`-EBUSY` callback conventions, and CONFIG stubs collapse the whole interface to `-ENODEV`.
