# Research: sources/bpf-next/include/keys/trusted_pkwm.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/trusted_pkwm.h`
PKWM trusted-key backend header. It declares `pkwm_trusted_key_ops`, defines `struct trusted_pkwm_options` with `wrap_flags`, and provides a `dump_options()` helper that decodes secure-boot-related bits via `BIT(0)`/`BIT(1)` and `pr_debug()`. Risk/study note: the conditional logging logic treats the two secure-boot bits asymmetrically, so reading the helper is necessary to understand the policy encoding.
