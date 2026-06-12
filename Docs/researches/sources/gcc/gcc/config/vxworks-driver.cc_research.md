# Research: sources/gcc/gcc/config/vxworks-driver.cc

## Purpose
This driver-side helper performs VxWorks-specific early option rewriting before language-specific driver hooks run. Its single job is to force static linking for RTP links by default when `-mrtp` is present and the user did not explicitly choose a link mode.

## Important APIs/data structures
- `vxworks_driver_init(unsigned int *, struct cl_decoded_option **)`: scans and possibly rewrites the decoded option array.
- `struct cl_decoded_option`: GCC driver option record inspected for `opt_index` and missing-argument errors.
- `generate_option(...)`: appends a synthesized `-static` option when required.
- `XNEWVEC(...)`: allocates the replacement option vector.

## Control flow
The function walks decoded options once, tracking three booleans: whether compilation stops before linking, whether `-mrtp` was requested, and whether any link-kind switch such as `-static`, `-shared`, `-Bstatic`, or `-Bdynamic` was already supplied. If the invocation will link, targets an RTP, and lacks an explicit link mode, it allocates a new option array, copies existing options, and appends synthesized `OPT_static`.

## Dependencies
It depends on core driver headers such as `opts.h` and `tm.h`, and on GCC’s generated option indices like `OPT_static` and `OPT_mrtp`. Memory allocation and option materialization come from the generic driver runtime rather than VxWorks-specific code.

## Integration points
`vxworks.h` installs this through `GCC_DRIVER_HOST_INITIALIZATION`, so the logic runs for VxWorks targets during driver startup. The result affects later spec processing and language driver hooks by making the default link mode explicit in the option stream.

## Risks
The behavior is deliberately narrow but easy to misread: it only injects `-static` for true link steps, and only when the user gave no link-kind hint. Future link-mode options would need to be added to the switch list here or the defaulting logic could become stale.

## Test/build signals
Useful signals are driver tests that compare the final linker command for `-mrtp` links with and without explicit `-static`, `-shared`, `-c`, or `-E`. Build-time evidence is limited to successful compilation of the driver and absence of option-table mismatches against current `OPT_*` enums.
