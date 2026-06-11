# Research: sources/bpf-next/fs/nfsd/xdr4cb.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/xdr4cb.h`
Purpose: callback-side XDR sizing constants for NFSv4 backchannel operations. It does not define executable logic; it defines the word-count budgeting used when composing or parsing callback compounds.

Important symbols/configuration: constants like `cb_compound_enc_hdr_sz`, `cb_sequence_enc_sz`, `NFS4_enc_cb_recall_sz`, `NFS4_enc_cb_offload_sz`, `NFS4_enc_cb_getattr_sz`, and matching decode sizes. The formulas compose fixed XDR component sizes such as session IDs, filehandles, stateids, verifier payloads, and opaque owner limits.

Dependencies/integration: these sizes support the callback RPC code paths implied by the callback-related tracepoints and NFSv4 callback structures in `xdr4.h`. Correct sizing is important for preallocating RPC buffers and validating encode/decode paths.

Risks: purely macro-based size math is easy to drift from the real wire format if structures or op payloads change elsewhere. Because everything is in XDR words, off-by-one or padding mistakes would show up as hard protocol bugs rather than compile errors.

Study notes: treat this as protocol accounting. It is most useful when reviewing callback encoder/decoder implementations elsewhere.
