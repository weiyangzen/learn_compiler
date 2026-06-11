# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.h`
Purpose: declaration header for EIP93 shared helpers.  
Important symbols/configuration: prototypes for descriptor access, SA record initialization, status-word error parsing, and HMAC precompute.  
Dependencies: depends on local core types but intentionally keeps includes minimal.  
Integration role: imported by cipher, AEAD, hash, and main code to reuse common engine logic.  
Risks/study notes: interface is small but performance-critical; most driver behavior routes through these helpers.
