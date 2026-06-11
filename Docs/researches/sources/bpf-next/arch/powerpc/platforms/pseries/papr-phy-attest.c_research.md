# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-phy-attest.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-phy-attest.c`
- Purpose: userspace interface for the sequence-based RTAS `ibm,physical-attestation` call.
- Important symbols/config: `struct rtas_phy_attest_params`, `rtas_physical_attestation()`, sequence helpers `phy_attest_sequence_begin/end`, `papr_phy_attest_create_handle()`, miscdevice `/dev/papr-physical-attestation`.
- Dependencies: RTAS work-area API, UAPI `papr-physical-attestation.h`, shared blob/sequence helpers in `papr-rtas-common.*`, `rtas_ibm_physical_attestation_lock`.
- Integration role: copies the user-provided attestation command into a RTAS-addressable work area, runs the complete response sequence in-kernel, and returns an FD for reading the accumulated response.
- Risks: command length comes from a big-endian field in the user-supplied command block and is trusted for the initial work-area copy; response handling relies on firmware honoring the work-area size and only warns on overflow.
- Study notes: unlike `papr-indices`, the per-request parameter object is dynamically allocated and freed in `phy_attest_sequence_end()` after blob generation completes.
