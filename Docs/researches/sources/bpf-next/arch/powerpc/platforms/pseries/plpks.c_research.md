# Research: sources/bpf-next/arch/powerpc/platforms/pseries/plpks.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks.c`
- Purpose: core POWER LPAR Platform KeyStore implementation, including config discovery, password/auth handling, object read/write/remove, signed updates, wrapping/unwrap support, and kexec password handoff.
- Key symbols/config: global cached config fields (`version`, `maxobjsize`, `supportedpolicies`, `wrappingfeatures`, etc.) are populated by `_plpks_get_config()`; object identity is encoded by `construct_label()`, authorization by `construct_auth()`, and most hypervisor status handling funnels through `pseries_status_to_err()`. Public entry points include `plpks_{read,write,remove}_*`, `plpks_signed_update_var()`, `plpks_gen_wrapping_key()`, `plpks_wrap_object()`, `plpks_unwrap_object()`, and FDT helpers for preserving the OS password across kexec.
- Dependencies/integration/risk: depends on many PAPR hcalls (`H_PKS_*`), memblock/FDT early boot hooks, endian helpers, and firmware feature checks. Risks/study notes: many buffers must not cross page boundaries and are over-allocated/aligned manually; busy-loop handling varies by call; wrap/unwrap size math is local policy (`+/- 1024`) rather than firmware-derived; and correctness of secure-variable callers depends on label/auth conventions here.
