# Research: sources/bpf-next/security/keys/trusted-keys/Makefile

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/Makefile`
- Purpose: builds the `trusted` key module and conditionally includes backend sources.
- Important symbols/config: `obj-$(CONFIG_TRUSTED_KEYS) += trusted.o`, `trusted-y += trusted_core.o`, per-backend additions, and the explicit ASN.1 header generation dependency for `trusted_tpm2.o`.
- Dependencies: backend objects are gated by the corresponding Kconfig symbols; TPM support includes `tpm2key.asn1.o`.
- Integration role: encodes the trusted-key build composition and the fact that all backends share one `trusted.o` module image around `trusted_core.o`.
- Risks: build ordering matters for generated ASN.1 artifacts; backend source inclusion must stay consistent with `trusted_key_sources[]` in `trusted_core.c`.
- Study notes: the explicit `$(obj)/trusted_tpm2.o: $(obj)/tpm2key.asn1.h` rule is the ABI/tooling-relevant detail here.
