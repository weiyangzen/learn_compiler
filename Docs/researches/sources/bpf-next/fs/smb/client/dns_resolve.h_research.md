# Research: sources/bpf-next/fs/smb/client/dns_resolve.h

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dns_resolve.h`
- Purpose: public DNS resolution declarations plus UNC helper.
- Important symbols: `dns_resolve_name()` and inline `dns_resolve_unc()`, which extracts the hostname component from a UNC path and resolves it.
- Dependencies: CIFS string helpers (`extract_unc_hostname`) and address conversion consumers in the rest of the client.
- Integration role: small but central glue used by DFS parsing and reconnect logic to avoid duplicating UNC hostname extraction.
- Risks: `dns_resolve_unc()` only validates `strlen(unc) < 3` and non-empty extracted hostname; malformed-but-longer UNC forms are delegated to `extract_unc_hostname()` behavior.
- Study notes: callers pass `dom` opportunistically, often from DFS-root session domain state, so resolution behavior can differ between normal mounts and DFS-derived targets.
