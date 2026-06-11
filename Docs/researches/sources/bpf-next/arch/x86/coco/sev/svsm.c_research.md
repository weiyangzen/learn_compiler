# Research: sources/bpf-next/arch/x86/coco/sev/svsm.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/svsm.c`
Purpose: implements SVSM-backed services for SNP guests, including generic SVSM call transport, SVSM-based `pvalidate`, attestation buffer calls, and vTPM probing/command dispatch.

Important symbols/configuration: early/boot CAA state (`boot_svsm_ca_page`, `boot_svsm_caa_pa`), per-CPU CAA pointers, `svsm_perform_call_protocol()`, `svsm_pval_pages()`, `snp_issue_svsm_attest_req()`, `snp_svsm_vtpm_send_command()`, and `snp_svsm_vtpm_probe()`.

Dependencies: GHCB protocol version (`ghcb_version`), `verify_exception_info()` and exception forwarding, SVSM ABI helpers/macros from `asm/sev.h`, and shared CAA selectors from `internal.h`.

Integration role: provides the alternate privileged-service path when Linux runs under an SVSM at nonzero VMPL. `core.c` switches to this path for page validation and optionally exposes an SVSM-backed TPM platform device.

Risks: call transport retries only on `-EAGAIN`; any mismatched pending/result handling becomes fatal to service availability. `svsm_pval_pages()` stores 2M-size failures for 4K fallback, so buffer/count handling is correctness-critical.

Study notes: compare `svsm_pval_pages()` against `core.c:pval_pages()` to see how SVSM replaces direct `PVALIDATE` execution. The CAA physical/virtual split matters for early boot.
