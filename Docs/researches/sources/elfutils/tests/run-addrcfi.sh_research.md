# Research: sources/elfutils/tests/run-addrcfi.sh

Source group: `group-004724-1dc3e5df8b4b`
Grouped report: `Docs/researches/groups/group-004724-1dc3e5df8b4b_research.md`

## `sources/elfutils/tests/run-addrcfi.sh`
- Purpose: regression test for the `addrcfi` helper, verifying address-to-CFI decoding across many architectures and across both `.eh_frame` and `.debug_frame`.
- Important symbols/configuration: sources `test-subr.sh`; uses `testfiles` and `testrun_compare`; invokes `${abs_builddir}/addrcfi -e <file> <address>`. Expected output checks range selection, return-address register, CFA expression, and per-register unwind rules.
- Coverage visible here: `EM_386`, `EM_X86_64`, `EM_PPC`, `EM_PPC64`, `EM_S390` 32/64, `EM_ARM`, `EM_AARCH64`, x32, and `EM_CSKY`. It explicitly tests cases where only one of `.eh_frame` or `.debug_frame` has matching CFI.
- Dependencies/integration role: depends on architecture-specific register naming and default ABI CFI supplied by elfutils backends; this is effectively an integration test for DWARF CFI lookup, frame-section selection, and register-rule pretty-printing.
- Risks/study notes: extremely brittle by design because expected output includes exact register inventories and names. Good file to study backend-specific unwind conventions and section precedence/missing-section behavior. The PPC blocks also show intentional asymmetry between debug and exception unwind data.
