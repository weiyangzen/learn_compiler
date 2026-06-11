# Research: sources/bpf-next/include/linux/iio/backend.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/backend.h`
- Purpose: generic framework API for IIO backend devices that provide data-interface, buffering, calibration, or digital-processing services to frontend converters/sensors.
- Important symbols: backend enums for data types/sources/test patterns/sample triggers/interface/filter types/capabilities, `struct iio_backend_data_fmt`, large callback table `struct iio_backend_ops`, registration descriptor `struct iio_backend_info`, helper macro `IIO_BACKEND_EX_INFO`, and the comprehensive set of wrapper APIs (`iio_backend_*`, `devm_iio_backend_*`).
- Dependencies/integration: depends on IIO core types, fwnode lookup, debugfs, and buffer interfaces. It formalizes a frontend/backend split across distinct devices.
- Risks: capability bits are looser than direct op presence; consumers should check both capability and return codes. Many operations are optional and device-specific, so fallbacks must be explicit.
- Study notes: this is a subsystem framework header; learn the wrapper API surface before diving into any specific backend implementation.
