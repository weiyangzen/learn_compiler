# Research: sources/gcc/gcc/config/nvptx/offload.h

## Purpose
This header declares the OpenACC/OpenMP offload device identity for the NVPTX target so runtime-facing code can answer `acc_on_device` queries consistently.

## Important APIs/data structures
- Includes `gomp-constants.h` for runtime device-id constants.
- Defines `ACCEL_COMPILER_acc_device` as `GOMP_DEVICE_NVIDIA_PTX`.

## Control flow
There is no executable control flow. Inclusion of this header during NVPTX offload builds binds the accelerator device macro to the NVIDIA PTX runtime identifier.

## Dependencies
- Depends entirely on `gomp-constants.h` for the `GOMP_DEVICE_NVIDIA_PTX` constant.

## Integration points
- Used by offload-capable compilation/runtime paths that need the accelerator device id.
- Complements the larger NVPTX backend in `nvptx.cc`, which emits PTX code and offload metadata but does not define this constant itself.

## Risks
- The file is intentionally minimal; the only real risk is drift if runtime device identifiers change in `gomp-constants.h` or if NVPTX offload support is renamed elsewhere.

## Test/build signals
- Build signal is simply successful inclusion and compilation.
- Functional signal is correct `acc_on_device` behavior for NVPTX offload runtimes, which would be exercised indirectly by libgomp/OpenACC tests.
