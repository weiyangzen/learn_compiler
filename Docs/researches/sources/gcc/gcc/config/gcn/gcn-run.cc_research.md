# Research: sources/gcc/gcc/config/gcn/gcn-run.cc

## Purpose
This file implements a standalone launcher for AMD GCN kernels. It dynamically loads the HSA runtime, selects a GPU agent, loads an HSACO image, allocates device-side kernel arguments/heap/stack, launches `_init_array`, `main`, and `_fini_array` kernels, relays device printf-style output, and returns the kernel exit code to the host process.

## Important APIs/data structures
- Global runtime state: `debug`, `device`, `queue`, `init_array_kernel`, `fini_array_kernel`, `main_kernel`, `executable`, `kernargs_region`, `heap_region`, `kernarg_segment_size`, `group_segment_size`, `private_segment_size`.
- HSA entry-point table: `struct hsa_runtime_fn_info` with function pointers for init, agent/region queries, executable loading, signals, memory operations, and queue operations.
- Support helpers: `usage`, `version`, `init_hsa_runtime_functions`, `hsa_fatal`, `get_gpu_agent`, `get_memory_region`, `get_kernarg_region`, `get_heap_region`, `init_device`, `read_file`, `load_image`, `device_malloc`.
- Kernel ABI structures:
  - `struct kernargs` combines the expected kernel ABI fields with `struct output output_data`.
  - Local `struct argdata` in `main` packages `argv` pointers and strings.
- Output relay: `gomp_print_output`.
- Launch helper: `run`.
- Program entry point: `main`.

## Control flow
- `main` parses `--help`, `--version`, and `--debug`, then identifies the HSACO path and remaining kernel arguments.
- `init_device`:
  - `dlopen`s the HSA runtime and resolves every required symbol into `hsa_fns`,
  - initializes HSA,
  - finds the first GPU agent,
  - creates a queue,
  - locates a kernarg region and a coarse-grained heap region.
- `load_image` reads the HSACO file, creates an executable, deserializes and loads the code object, freezes it, then looks up `_init_array.kd`, `_fini_array.kd`, and `main.kd`, capturing the kernel object handles and the main kernel’s segment sizes.
- `main` then computes argument-string storage size, reads `GCN_STACK_SIZE`, allocates:
  - a `kernargs` block in kernarg memory,
  - argument-pointer/string storage in kernarg memory,
  - a heap in coarse-grained device memory,
  - a stack in device memory.
- Host code populates the ABI-visible fields, initializes the device heap size, and clears the output ring buffer.
- `run` submits one single-workgroup dispatch:
  - creates a completion signal,
  - writes a dispatch packet for a fixed `1 x 64 x 1` grid/workgroup shape,
  - rings the queue doorbell,
  - polls for completion while draining device output through `gomp_print_output`,
  - prints remaining output and destroys the signal.
- `main` runs `init_array`, then `main`, stores the return value, then runs `fini_array`.
- Exit-value postprocessing checks sentinel encodings (`0xcafe`, `0xffff`, `0`) to detect unset values, signal exits, or corruption, then frees device resources, destroys the executable/queue, shuts down HSA, and returns the low byte.

## Dependencies
- Depends on HSA runtime headers and the dynamically loaded `libhsa-runtime64.so.1`.
- Includes `../../../libgomp/config/gcn/libgomp-gcn.h` for shared ABI structs such as `kernargs_abi`, `output`, `printf_data`, and `heap`.
- Assumes the HSACO exports kernels named `_init_array.kd`, `_fini_array.kd`, and `main.kd`.
- Uses POSIX APIs like `dlopen`, `dlsym`, `usleep`, `signal.h`, file I/O, and standard memory allocation.

## Integration points
- Intended as an external runtime tool for executing standalone GCN kernels produced by the compiler.
- Shares ABI contracts with libgomp’s GCN runtime structures and with the compiler-generated kernel signature `int main(int argc, char **argv)`.
- The fixed dispatch shape and output-buffer polling are part of the expected compiler/runtime contract for these standalone kernels.

## Risks
- Resource management is mostly fail-fast; any HSA failure exits the process immediately, so partial cleanup is limited.
- The launcher assumes a single GPU and picks the first one found.
- Dispatch dimensions are hard-coded for a specific execution model; kernels expecting different launch geometry are not supported here.
- `kernarg_segment_size` is read but not used to size or validate the allocated `kernargs` block.
- Exit-value interpretation relies on sentinel bit patterns shared with device-side runtime code.

## Test/build signals
- Strong signals include successful dynamic loading of the HSA runtime, successful symbol resolution, and correct execution of simple standalone GCN kernels with output and exit codes.
- Regression indicators include HSA load failures, symbol lookup failures for the expected kernels, output-buffer overflow warnings, and inconsistent exit-value sentinel handling.
