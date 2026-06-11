# Research: sources/bpf-next/include/net/phonet/gprs.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/phonet/gprs.h`
- Purpose: minimal API for GPRS-over-Phonet pipe endpoint sockets.
- Important symbols: `pep_writeable`, `pep_write`, `pep_read`, `gprs_attach`, `gprs_detach`.
- Dependencies: only forward declarations for `sock` and `sk_buff`.
- Integration role: companion API for Phonet PEP sockets when used as GPRS transport endpoints.
- Risks/study notes: no type/context detail is exposed here; semantics depend entirely on out-of-header implementation.
