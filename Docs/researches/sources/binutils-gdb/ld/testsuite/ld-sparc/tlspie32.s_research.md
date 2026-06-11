# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie32.s`
32-bit SPARC PIE TLS transformation test. It defines executable TLS vars `tls_gd`, `tls_ld`, `tls_ie`, then function `foo` exercises GD->IE for external `sG1`, GD->LE for executable `tls_gd`, LD->LE for `tls_ld`, and IE->LE for `tls_ie` using `%tgd_*`, `%tldm_*`, `%tldo_*`, `%tie_*` sequences. Integration is linker relaxation in a PIE context, with `%g7` as thread pointer. Risk/study: comments state expected model transitions explicitly and are the study roadmap.
