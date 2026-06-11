# Research: sources/bpf-next/fs/afs/cm_security.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/cm_security.c`
Purpose: handles RxRPC out-of-band challenges and, when enabled, builds cache-manager RxGK security material including YFS callback tokens. Key symbols: `afs_respond_to_challenge()`, `afs_process_oob_queue()`, `afs_create_token_key()`, `afs_create_yfs_cm_token()`.
Dependencies: RxRPC kernel APIs, Kerberos crypto helpers, `protocol_yfs.h`, AFS service IDs, and optional `CONFIG_RXKAD`/`CONFIG_RXGK`. Integration role: security glue for authenticated callback/service traffic.
Risks: highly protocol/crypto sensitive code with manual XDR sizing/layout and encryption buffer construction; challenge handling rejects unsupported service/security combinations explicitly. Study notes: YFS RxGK appdata embeds client/server UUIDs, capabilities, a generated callback key, and an encrypted token container.
