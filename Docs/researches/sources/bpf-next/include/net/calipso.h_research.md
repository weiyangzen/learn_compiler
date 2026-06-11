# Research: sources/bpf-next/include/net/calipso.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/calipso.h`
Purpose: definitions for CALIPSO IPv6 security labeling support per RFC 5570.

Important symbols/configuration: DOI constants (`CALIPSO_DOI_UNKNOWN`, `CALIPSO_MAP_*`), `struct calipso_doi` with `refcount`, `list`, and `rcu` fields, sysctl externs `calipso_cache_enabled` / `calipso_cache_bucketsize`, and public API `calipso_init()`, `calipso_exit()`, `calipso_validate()` gated by `CONFIG_NETLABEL`.

Dependencies: NetLabel/request-socket/skbuff infrastructure, RCU, list management, refcounting, and unaligned-access helpers.

Integration role: NetLabel/CALIPSO support layer for managing DOI definitions and validating CALIPSO IPv6 options on packets. The config stubs make the interface compile away cleanly when NetLabel is disabled.

Risks: DOI objects are refcounted and RCU-managed, so readers/writers must coordinate correctly. Validation is security-relevant; a permissive stub returning `true` when `CONFIG_NETLABEL` is disabled is intentional but means policy is entirely absent in that build.

Study notes: this header is small but security-sensitive. The most important clue is the lifetime model in `struct calipso_doi`; implementation study should focus on DOI lookup/cache/update and packet-option parsing.
