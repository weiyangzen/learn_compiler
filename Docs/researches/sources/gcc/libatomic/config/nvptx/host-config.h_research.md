# Research: sources/gcc/libatomic/config/nvptx/host-config.h

## Purpose
Supplies NVPTX with the same generic protection-wrapper shape used on POSIX and MinGW targets, mapping protected fallback operations onto `libat_lock_1` and `libat_unlock_1`.

## Important APIs/Data Structures
- `protect_start` acquires a one-address lock and returns a dummy `UWORD`.
- `protect_end` releases the corresponding lock.
- `protect_start_end` signals that the wrappers are installed.
- The header comment explicitly notes it was copied from the POSIX variant.

## Control Flow
If no earlier layer defined `protect_start_end`, the header declares the lock functions, installs inline wrappers, and then includes the next host configuration layer.

## Dependencies
- `libat_lock_1` and `libat_unlock_1`, implemented for NVPTX in `config/nvptx/lock.c`.
- Generic libatomic fallback code that calls `protect_start` and `protect_end`.

## Integration Points
Unsupported NVPTX atomics use these wrappers to serialize through the single global software lock implemented in the companion `lock.c`. The header is therefore the glue between generic fallback algorithms and the GPU-oriented lock backend.

## Risks
Because the backend is a single global spin lock, this wrapper can serialize far more than necessary and become a hotspot under contention. The close copy from POSIX also means target-specific assumptions may be easy to overlook during maintenance.

## Test/Build Signals
Link success requires the NVPTX lock symbols to be present. Runtime coverage should include fallback atomics on multiple addresses to confirm that the protection wrapper works even though the backend ignores the address argument entirely.
