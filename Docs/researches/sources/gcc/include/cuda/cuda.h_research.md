# Research: sources/gcc/include/cuda/cuda.h

## Purpose

This header provides a GCC-shipped subset of the CUDA Driver API so CUDA-aware code can compile without depending on NVIDIA’s proprietary toolkit headers. It is an ABI shim rather than a full implementation: it defines enough opaque handles, enums, structs, constants, and function prototypes for code generation or runtime interaction against the CUDA driver.

## Important APIs/data structures

- Version marker: `CUDA_VERSION 8000`.
- Opaque handle and scalar types: `CUcontext`, `CUdevice`, `CUdeviceptr`, `CUevent`, `CUfunction`, `CUlinkState`, `CUmodule`, `CUarray`, `CUstream`, `CUuuid`.
- Status and capability enums: `CUresult`, `CUdevice_attribute`, `CUmemAttach_flags`, `CUfunction_attribute`, `CUjit_option`, `CUjitInputType`, `CUlimit`, `CUmemorytype`, `CUpointer_attribute`.
- Transfer descriptors: `CUDA_MEMCPY2D`, `CUDA_MEMCPY3D`, `CUDA_MEMCPY3D_PEER`.
- Launch and stream constants: `CU_LAUNCH_PARAM_END`, `CU_LAUNCH_PARAM_BUFFER_POINTER`, `CU_LAUNCH_PARAM_BUFFER_SIZE`, `CU_STREAM_DEFAULT`, `CU_STREAM_NON_BLOCKING`.
- Driver entry points grouped around contexts, devices, events, JIT linking, memory, module loading, kernel launch, pointer queries, occupancy, and streams.

## Control flow

This file is declarative, but the API organization implies the runtime sequence expected by callers. Initialization begins with `cuInit`, then device discovery (`cuDeviceGetCount`, `cuDeviceGet`, `cuDeviceGetAttribute`, `cuDeviceGetName`) and context management (`cuCtxCreate`, `cuCtxPushCurrent`, `cuCtxPopCurrent`, `cuCtxSynchronize`, `cuCtxDestroy`). Module loading and JIT paths (`cuModuleLoad*`, `cuLinkCreate`, `cuLinkAddData`, `cuLinkComplete`) provide executable GPU code objects and functions.

Data motion and execution then occur through memory-allocation calls (`cuMemAlloc*`, `cuMemFree*`), copy descriptors (`cuMemcpy*`, `cuMemcpy2D*`, `cuMemcpy3D*`), and kernel launch (`cuLaunchKernel`). Streams and events provide asynchronous coordination via `cuStreamCreate`, `cuStreamSynchronize`, `cuEventRecord`, `cuEventSynchronize`, and callback registration. The header also aliases `cuCtxCreate` to `cuCtxCreate_v2`, reflecting versioned driver entry naming while exposing a stable macro-level name to callers.

## Dependencies

- `<stdlib.h>` for `size_t`.
- A CUDA driver implementation available at link and runtime; this header alone does not supply definitions.
- Platform pointer model assumptions for `CUdeviceptr`, which changes width between LP64/Win64 and narrower targets.
- C or C++ callers via the `extern "C"` wrapper.

## Integration points

- Serves as a compatibility boundary between GCC-generated CUDA support code and the vendor driver ABI.
- Opaque handles make it suitable for direct FFI-style use without exposing toolkit-private structures.
- JIT-linking and module-loading APIs connect code generation outputs such as PTX to runtime execution.
- Copy descriptors and pointer-attribute queries integrate host memory, device memory, arrays, and unified memory into one API surface.

## Risks

- The header intentionally covers only part of the CUDA Driver API, so code that assumes toolkit-header completeness may still fail to compile.
- `CUDA_VERSION` is fixed at 8000, which can drift from modern driver capabilities and lead to missing enums or prototypes.
- ABI compatibility depends on these declarations matching the real driver precisely; any mismatch in enum values, struct layout, or calling conventions would be severe.
- Because most handle types are `void *`, type misuse is easy for callers and cannot be caught strongly at compile time.

## Test/build signals

- Build-time success requires only this header and a consumer that accepts the declared subset.
- Link-time success depends on the CUDA driver library exporting the declared symbols.
- Runtime smoke tests typically follow the sequence `cuInit` -> device/context creation -> allocation/copy -> module/function lookup -> launch/synchronize.
- Errors surfaced through `CUresult` and `cuGetErrorString` / `cuGetErrorName` are the primary operational signals implied by this file.
