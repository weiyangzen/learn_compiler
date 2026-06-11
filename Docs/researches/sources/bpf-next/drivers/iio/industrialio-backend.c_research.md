# Research: sources/bpf-next/drivers/iio/industrialio-backend.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-backend.c`
- Purpose: generic frontend/backend aggregation layer for IIO devices, where a frontend owns userspace/IIO exposure and delegates hardware-specific operations to registered backend providers.
- Important symbols: `struct iio_backend`, global `iio_back_list` plus `iio_back_lock`, op-dispatch macros `iio_backend_op_call()` / `_ptr_` / `_void_`, registration/get APIs `devm_iio_backend_register()`, `devm_iio_backend_get()`, `devm_iio_backend_fwnode_get()`, and many exported wrappers for backend capabilities (`*_enable`, `*_data_format_set`, `*_test_pattern_set`, `*_request_buffer`, etc.).
- Dependencies/configuration: depends on `linux/iio/backend.h`, core device links, firmware-node references (`io-backends`, `io-backend-names`), devm action cleanup, and optional `CONFIG_DEBUG_FS` for per-backend `backendN/` debugfs files.
- Integration role: providers register an `iio_backend_info` with ops/caps/name/private data; consumers resolve backends by firmware reference, gain a module ref plus device link, and then use this file’s exported helpers as a stable indirection layer rather than calling provider ops directly.
- Risks: `iio_backend_from_indio_dev_parent()` explicitly rejects ambiguous “one frontend, multiple backends” lookup for ext-info helpers unless the frontend provides a more explicit mapping; `iio_backend_extend_chan_spec()` forbids backends from replacing frontend ext-info handlers; several getters validate enum ranges after provider callbacks, so buggy providers surface as `-EINVAL`.
- Study notes: this file is mostly policy and lifetime management, not hardware logic. The core pattern is “validate generic arguments, call optional backend op, bind cleanup with devm”.
