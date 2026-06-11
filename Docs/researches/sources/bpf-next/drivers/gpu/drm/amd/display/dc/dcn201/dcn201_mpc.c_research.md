# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.c`
DCN2.01 MPC implementation mostly inherits older MPC behavior but adds output rate-control programming. `mpc201_set_out_rate_control()` writes rate-control and optional flow-control fields in `MUX[opp_id]`, `mpc201_init_mpcc()` initializes software MPCC bookkeeping, and `dcn201_mpc_construct()` installs a vtable that mixes `mpc1_*`, `mpc2_*`, and one DCN201-specific function. Study note: integration is strongly polymorphic, so visible logic is only the delta on top of common MPC code.
