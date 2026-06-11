# Research: sources/bpf-next/arch/arm64/kvm/pauth.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/pauth.c`
Purpose: minimal pointer-authentication emulation for nested guest-hypervisor `ERETAA`/`ERETAB`.

Important symbols/configuration:
- `compute_pac()`: installs guest instruction key into `APGA`, runs `PACGA`, then restores host key.
- `effective_tbi()`, `compute_bottom_pac()`, `compute_pac_mask()`: reconstruct PAC bit placement from guest `TCR_EL2`/E2H/TBI/TBID.
- `corrupt_addr()`: synthesizes architecturally invalid return addresses on auth failure.
- `kvm_auth_eretax()`: main authenticate-and-rewrite routine using guest `APIA*`/`APIB*` keys and `SCTLR_EL2.EnIA/EnIB`.

Dependencies/integration:
- Depends on EL2 sysreg context, PAuth key install helpers, and ESR decoding for `ERETAB`.
- Intended only inside nested ERETAx emulation.

Risks:
- File explicitly says assumptions are baked in and not reusable.
- `compute_bottom_pac()` hardcodes `mintxsz`/`maxtxsz` with a FIXME for future VA-size features.
- Preemption is disabled while swapping APGA keys; misuse outside this path would be dangerous.

Study notes:
- The main control flow is short: choose key, canonicalize pointer, recompute PAC, either accept canonical target or corrupt/XOR it depending on `PAuth2`.
