# Research: sources/gcc/gcc/config/gcn/offload.h

## Purpose
This header provides the minimal target-specific offload identity needed by GCC's OpenACC support for AMD GCN, mapping `acc_on_device` queries onto libgomp's GCN device kind.

## Important APIs/Data Structures
- Includes `gomp-constants.h`.
- Defines `ACCEL_COMPILER_acc_device` as `GOMP_DEVICE_GCN`.

## Control Flow
There is no runtime control flow. The header is consumed at compile time so code that tests the accelerator device kind expands to the GCN-specific libgomp constant.

## Dependencies
- Direct dependency on `gomp-constants.h` for `GOMP_DEVICE_GCN`.
- Protected by include guard `GCC_GCN_OFFLOAD_H`.

## Integration Points
- Used by OpenACC/OpenMP offload-support code that needs a backend-specific accelerator identifier.
- Couples the AMD GCN compiler target to libgomp's shared device-numbering scheme.

## Risks
- The file is intentionally tiny, so the main risk is drift if libgomp renumbers or renames `GOMP_DEVICE_GCN`.
- Any mismatch would show up as incorrect `acc_on_device` behavior rather than a local compile error if the constant still exists.

## Test/Build Signals
- Build failures would be immediate if `gomp-constants.h` stopped exporting `GOMP_DEVICE_GCN`.
- Functional signals come from OpenACC runtime tests that exercise device-kind detection on GCN targets.
