# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sme_change_vl.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sme_change_vl.c`
- Purpose/role: negative SME sigframe test attempting to change streaming-SVE VL in a copied signal frame.
- Key symbols/deps/risks: `sme_get_vls()` requires at least two VLs; `fake_sigreturn_ssve_change_vl()` locates `ZA_MAGIC`, requires a bare `za_context`, rewrites `za->vl`, then executes fake sigreturn. Integration role is verifying kernel restore forbids VL mutation from userland.
