## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.cpp`
- Purpose: Implements Tachyon’s UI/event loop glue around scene rendering, frame timing, and pause/recycle behavior.
- Key symbols: `tachyon_video::on_process()` runs `rt_renderscene(global_scene)`, updates the window title with elapsed time, and may invalidate the full drawing area; `on_key()` handles `Esc`, space, and `p`; `rt_finalize()` waits for GUI/event progress after a render.
- Dependencies/integration: Uses `global_scene`, `global_window_title`, `global_usegraphics`, `video`, `drawing_area`, `gettimer()/timertime()`, and UI messaging. It is the bridge between the renderer core and the `common/gui/video.hpp` abstraction.
- Risks/study notes: Strong reliance on globals and mutable `video` state; `sprintf` into a fixed buffer is unchecked; `rt_finalize()` busy-waits/sleeps and is platform-conditional, so responsiveness and shutdown semantics depend on GUI mode.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.hpp`
- Purpose: Declares the Tachyon-specific `video` subclass used by the example UI.
- Key symbols: `tachyon_video` adds `updating_mode`, `recycling`, `pausing`, and overrides `on_process()` and `on_key(int)`; exports global `tachyon_video *video`.
- Dependencies/integration: Inherits from `common/gui/video.hpp` and is referenced by tracing backends for pixel output and frame progression.
- Risks/study notes: The global `video` pointer is central to rendering and UI coordination, so lifetime/order-of-initialization bugs would be high impact.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.cpp`
- Purpose: Defines procedural and image-based texture functions plus texture-system initialization.
- Key symbols: `standard_texture`, `image_cyl/sphere/plane_texture`, `grit_texture`, `checker_texture`, `cyl_checker_texture`, `wood_texture`, `marble_texture`, `gnoise_texture`; noise support via `NoiseMatrix`, `InitNoise()`, `Noise()`, and `InitTextures()`.
- Dependencies/integration: Relies on `texture`/`ray`/`vector`/`color` from `types.hpp`, geometry helpers like `xyztocyl`/`xyztospr`, `ImageMap`, `ResetImages`, and shared C RNG state via `rand()`.
- Risks/study notes: Texture functions ignore `ry` in many cases and use global `rand()`, which is not thread-safe/deterministic under parallel renderers; `InitNoise()` appears intended to wrap edges, but the self-assignment logic is subtle and worth verifying when studying correctness.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.hpp`
- Purpose: Public declarations for Tachyon texture functions.
- Key symbols: Prototypes for all texture callbacks, `Noise`, and `InitTextures`.
- Dependencies/integration: Exposes the callback ABI used by `texture.texfunc` in `types.hpp`.
- Risks/study notes: `InitTextures` is declared twice; otherwise this is a thin C-style interface header.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tgafile.cpp`
- Purpose: Implements minimal 24-bit uncompressed TGA writing and reading.
- Key symbols: `createtgafile`, `opentgafile`, `writetgaregion`, `readtga`.
- Dependencies/integration: Uses `rt_ui_message`, `rt_getmem`, and `imageio.hpp` error codes; region writes are designed for renderer output tiles/scanlines.
- Risks/study notes: File I/O is very manual and assumes a narrow TGA subset (`format == 2`, `depth == 24`); coordinate math in `writetgaregion()` is 1-based/18-byte-header sensitive; `readtga()` trusts allocations and mostly ignores malformed-header edge cases.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tgafile.hpp`
- Purpose: Declares the TGA file helper API.
- Key symbols: Writer open/create functions, `writetgaregion`, and `readtga`.
- Dependencies/integration: Used by trace/output code to emit image data and by texture/image loading paths for input.
- Risks/study notes: Uses `void*` for file handles, so type safety is intentionally minimal.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.hpp`
- Purpose: Declares the tracing API plus per-thread/per-patch parameter structs shared across backend implementations.
- Key symbols: `thr_parms`, `patch`, `thr_io_parms`, `trace(ray*)`, `thread_trace`, `thread_io`, `trace_shm`, `trace_region`, and two recursive trace helpers.
- Dependencies/integration: `scenedef`, `ray`, `color`, and output buffer ownership are centralized here; each `trace.*.cpp` provides one `thread_trace` implementation behind the same API.
- Risks/study notes: Header exposes a lot of backend plumbing and shared globals (`global_buffer`), so swapping implementations is compile-time rather than encapsulated runtime polymorphism.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.omp.cpp`
- Purpose: OpenMP row-parallel renderer backend with optional anti-aliasing.
- Key symbols: `render_one_pixel()`, `parallel_thread()`, `thread_trace()`.
- Dependencies/integration: Uses `camray`, `trace`, `max_objectid`, `drawing_area`, `video->next_frame()`, and OpenMP `parallel for schedule(runtime)`.
- Risks/study notes: Anti-alias jitter uses global `rand()` behind an `omp critical`, which serializes that hot path; rendering state is copied into file-static globals before the parallel region, so reentrancy is poor.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.serial.cpp`
- Purpose: Serial baseline renderer backend, structurally matching the parallel variants.
- Key symbols: Same `render_one_pixel()` logic as OpenMP/TBB backends but plain `for` loops in `parallel_thread()`.
- Dependencies/integration: Shares scene setup and `video` drawing path with all trace backends.
- Risks/study notes: Useful as the semantic reference implementation; still relies on static file-scope state and `std::rand()` for anti-aliasing, so “serial” here is execution mode, not a cleaner architecture.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.simple.cpp`
- Purpose: Single-source backend that can compile as serial, OpenMP, or oneTBB via `RUNTIME` macros.
- Key symbols: `RUNTIME_SERIAL`, `RUNTIME_OPENMP`, `RUNTIME_TBB`, `parallel_thread()`, and `thread_trace()`.
- Dependencies/integration: Pulls in OpenMP or `oneapi/tbb.h` conditionally; the loop body uses `drawing_area` and `video->next_frame()` exactly once per row.
- Risks/study notes: `unsigned int local_mbox[mboxsize];` uses `mboxsize` as a byte count, so the array is much larger than intended; this backend also omits anti-aliasing entirely, so it is not feature-equivalent to the others.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.taskq.cpp`
- Purpose: OpenMP task-queue backend that recursively subdivides the image into patches.
- Key symbols: `grain_size`, `DIVFACTOR`, recursive `parallel_thread(patch*, int)`, and env var `TASKQ_GRAINSIZE`.
- Dependencies/integration: Uses Intel/OpenMP task pragmas, `drawing_area` patch rendering, and the same ray/pixel kernel as other backends.
- Risks/study notes: Uses nonstandard `#pragma intel omp taskq`; recursive task generation plus stack `alloca` in leaves can stress runtime/stack; patch bounds mix inclusive and exclusive conventions and deserve close reading.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb.cpp`
- Purpose: oneTBB 2D blocked-range backend, with optional visualization of task/thread ownership.
- Key symbols: `parallel_task`, `oneapi::tbb::blocked_range2d`, env vars `TBB_NUM_THREADS`, `TBB_GRAINSIZE`, `TBB_PARTITIONER`, optional `MARK_RENDERING_AREA`.
- Dependencies/integration: Uses `global_control`, `parallel_for`, `spin_mutex`, `affinity_partitioner/simple_partitioner/auto_partitioner`, and `common/utility/get_default_num_threads.hpp`.
- Risks/study notes: Anti-alias jitter is protected by a `spin_mutex`, which can limit scaling; several file-static globals make the backend non-reentrant; `MyMutex2` is unused.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.tbb1d.cpp`
- Purpose: oneTBB backend using 1D row partitioning rather than 2D tiles.
- Key symbols: `parallel_task` over `blocked_range<int>`, env-configured `TBB_NUM_THREADS`, `TBB_GRAINSIZE`, `TBB_PARTITIONER`.
- Dependencies/integration: Same trace kernel as the 2D TBB backend, but work decomposition is row-based and each task draws full scanlines.
- Risks/study notes: Easier to reason about than the 2D variant, but likely less cache/load-balance flexible on irregular scenes; same serialized RNG hotspot and unused `MyMutex2`.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads.cpp`
- Purpose: POSIX/Win32 pthread backend with dynamic row-chunk self-scheduling.
- Key symbols: `schedule_thread_work`, `sched_nexty`, env vars `THR_NUM_THREADS` and `THR_GRAINSIZE`, `get_num_cpus()`.
- Dependencies/integration: Uses platform threads, mutexes, `drawing_area`, and the shared render kernel.
- Risks/study notes: Work scheduling is hand-rolled and protected by `MyMutex3`; anti-aliasing still serializes on a mutex around `rand()`; thread function signatures are cast unsafely to `pthread_create` expectations.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads2d.cpp`
- Purpose: Pthread backend using a prebuilt queue of 2D patches instead of row chunks.
- Key symbols: `work_queue_entry_t`, recursive `generate_work`, `generate_worklist`, `schedule_thread_work`.
- Dependencies/integration: Same core renderer, but patch scheduling happens before worker launch and workers pop queued `patch` objects.
- Risks/study notes: The work queue is heap-allocated and never freed in this file; patch generation is recursive and global-state driven; bounds conventions again need scrutiny because some dimensions are inclusive in generation but exclusive in drawing loops.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace_rest.cpp`
- Purpose: Holds backend-independent trace helpers: core ray shading dispatch, async-ish TGA write helper, and region entry points.
- Key symbols: `trace(ray*)`, `thread_io`, `trace_shm`, `trace_region`.
- Dependencies/integration: `trace()` delegates to `intersect_objects` and `shader`; `trace_shm` packages a `thr_parms` and calls the selected `thread_trace()` backend.
- Risks/study notes: `trace()` depends on `primary->depth > 0` for background fallback; `thread_io` assumes ownership of both `parms` and `buffer`; `trace_region()` currently ignores `tga` except in commented-out code.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.cpp`
- Purpose: Implements triangle object creation, intersection, normals, and bounding boxes.
- Key symbols: `newtri`, `newstri`, `tri_intersect`, `tri_normal`, `stri_normal`, `tri_bbox`, plus `tri_methods`/`stri_methods`.
- Dependencies/integration: Uses `object_methods`, custom allocators, vector math, `add_intersection`, and the `TRIANGLE_PRIVATE` structs from the header.
- Risks/study notes: Intersection is Möller-Trumbore style and adds all hits without checking `t > 0` locally, so downstream filtering matters; smoothed normals do not flip against incident direction, unlike flat normals.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.hpp`
- Purpose: Public triangle factory declarations plus private structure/method declarations when `TRIANGLE_PRIVATE` is set.
- Key symbols: `newtri`, `newstri`, `tri`, `stri`, and static helpers under the private block.
- Dependencies/integration: Serves both as API and implementation-detail header depending on compile-time macro.
- Risks/study notes: Mixed public/private use via macro is old-school and fragile, but it keeps the object layout co-located with the factory API.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/types.hpp`
- Purpose: Central type and constant definitions for the Tachyon example.
- Key symbols: numeric constants (`EPSILON`, `FHUGE`, etc.), `flt`, `vector`, `color`, `rawimage`, `scalarvol`, `texture`, `object_methods`, `object`, `intersection`, `intersectstruct`, `scenedef`, `ray`, `rpcmsg`.
- Dependencies/integration: Nearly every Tachyon source includes this; it effectively defines the renderer ABI and memory layout.
- Risks/study notes: Many fields are mutable and public; comments for `RT_DISPLAY_DISABLED/ENABLED` appear inverted relative to names; mailbox/intersection table sizes are fixed and can constrain scalability/features.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.cpp`
- Purpose: Provides pluggable UI callbacks for messages, progress, and user actions, with stderr fallback.
- Key symbols: `set_rt_ui_message`, `set_rt_ui_progress`, `rt_ui_message`, `rt_ui_progress`, `rt_ui_checkaction`.
- Dependencies/integration: Uses global `silent_mode`; renderer code calls these functions instead of writing directly to UI/console.
- Risks/study notes: Callback storage is global and unsynchronized; the fallback behavior is simple but sufficient for console runs.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.hpp`
- Purpose: Declares UI message levels and callback-facing functions.
- Key symbols: `MSG_0`..`MSG_5`, `MSG_ERR`, `MSG_ABORT`, and the three UI functions.
- Dependencies/integration: Message severity constants are used across renderer, file I/O, and utility code.
- Risks/study notes: Pure C-style API; no declaration for the `set_rt_ui_*` helpers visible in `ui.cpp`, so those are likely internal or declared elsewhere.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/util.cpp`
- Purpose: Implements timing, sleeping, memory helpers, and fatal error/reporting utilities.
- Key symbols: `rt_sleep`, `gettimer`, `timertime`, `rt_meminuse`, `rt_getmem`, `rt_freemem`, `rtbomb`, `rtmesg`.
- Dependencies/integration: Cross-platform timing branches depend on macros from `machine.hpp`/`util.hpp`; memory accounting uses `rt_mem_in_use` from `global.hpp`; `rtbomb` funnels through UI and `rt_finalize`.
- Risks/study notes: `rt_freemem()` subtracts zero bytes, so memory accounting is inaccurate; Unix timer implementation is macro-driven and split across preprocessor branches; fatal paths call `std::exit(-1)` directly.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/util.hpp`
- Purpose: Declares timer abstractions and utility helpers.
- Key symbols: platform-specific `timer` typedefs, `gettimer`, `timertime`, sleep/memory/error APIs.
- Dependencies/integration: Included widely by Tachyon code needing timing or allocator wrappers.
- Risks/study notes: Platform behavior depends heavily on compile-time macros; Windows app-family branch remaps `GetTickCount` to `GetTickCount64`.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vector.cpp`
- Purpose: Implements low-level vector and color arithmetic routines.
- Key symbols: `VDot`, `VCross`, `VLength`, `VNorm`, `VAdd`, `VSub`, `VAddS`, `Raypnt`, `VScale`, `ColorAddS`, `ColorAccum`, `ColorScale`.
- Dependencies/integration: Core math substrate for geometry, shading, and texturing.
- Risks/study notes: Straightforward scalar math; no SIMD or defensive handling beyond `VNorm`’s zero-length check.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vector.hpp`
- Purpose: Declares vector/color helper routines.
- Key symbols: All function prototypes implemented in `vector.cpp`.
- Dependencies/integration: Shared utility header for most math-heavy Tachyon modules.
- Risks/study notes: Minimal, stable API; the project also uses macros from `macros.hpp`, so both macro and function math paths coexist.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vol.cpp`
- Purpose: Implements scalar-volume object creation, ray marching, and raw volume loading.
- Key symbols: `newscalarvol`, `VoxelColor`, `scalar_volume_texture`, `LoadVol`, `scalarvol_bbox`.
- Dependencies/integration: Reuses `box` objects as volume bounds, stores `scalarvol` in `texture.img`, and calls `shade_transmission` for residual transparency.
- Risks/study notes: Volume loading is lazy and mutates shared `vol->loaded/data` without synchronization; ray marching uses nearest-neighbor sampling and many manual slab-intersection steps; `LoadVol` ignores short reads.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/vol.hpp`
- Purpose: Declares the volume-rendering entry points.
- Key symbols: `newscalarvol`, `LoadVol`, `scalar_volume_texture`.
- Dependencies/integration: API layer for scene-building code to create boxed scalar volumes with texture callbacks.
- Risks/study notes: Small header; all ownership rules live in implementation.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/CMakeLists.txt`
- Purpose: Builds the `parallel_preorder` example and defines run/perf/light-test targets.
- Key symbols/configuration: `set_common_project_settings(tbb)`, executable sources (`parallel_preorder.cpp`, `Graph.cpp`, `main.cpp`), links `TBB::tbb` and `Threads::Threads`, passes `${TBB_CXX_STD_FLAG}`.
- Dependencies/integration: Uses shared example CMake helpers from `../../common/cmake/common.cmake`.
- Risks/study notes: Light/perf args encode expected CLI contract; build is straightforward and oneTBB-centric.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/Graph.cpp`
- Purpose: Implements DAG generation, root-set derivation, pretty-printing, and per-cell evaluation.
- Key symbols: `Graph::create_random_dag`, `Graph::get_root_set`, `Graph::print`, `Cell::update`, `Cell` copy constructor.
- Dependencies/integration: Uses `ArityOfOp`, `Matrix` values, and `std::atomic<int> ref_count`; `get_root_set()` prepares graph state for `parallel_for_each` traversal.
- Risks/study notes: `create_random_dag()` uses `rand()%k`, so correctness depends on `k>0`; the `op > int(k)` guard ensures node 0 becomes a value node and prevents zero-divide on the first iteration.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/Graph.hpp`
- Purpose: Defines the graph model for the preorder example.
- Key symbols: `OpKind`, `ArityOfOp`, `Cell`, `Graph`.
- Dependencies/integration: `Cell::value_type` is `Matrix`; `ref_count` is the synchronization primitive consumed by the traversal body.
- Risks/study notes: `Cell`’s default constructor leaves fields uninitialized; callers must establish graph structure before traversal.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/Matrix.hpp`
- Purpose: Supplies a small dense matrix type to make graph-node computation nontrivial.
- Key symbols: `Matrix(float)` diagonal initializer and overloaded unary/binary `-`, `+`, `*`.
- Dependencies/integration: Used as `Cell::value_type`; multiplication is cubic over a fixed `20x20` array, which gives the traversal meaningful work.
- Risks/study notes: No bounds/optimization abstractions; default constructor leaves storage untouched until assigned.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/main.cpp`
- Purpose: CLI driver that constructs a DAG, repeatedly evaluates it in parallel, and reports timing.
- Key symbols/configuration: Globals `nodes`, `traversals`, `SilentFlag`; `ParseCommandLine`; per-thread-count loop with `oneapi::tbb::global_control`.
- Dependencies/integration: Calls `ParallelPreorderTraversal(root_set)` from `parallel_preorder.cpp`; uses shared CLI utilities and TBB tick timing.
- Risks/study notes: Seeds `rand(2)` for reproducibility; graph is rebuilt once per thread-count test, then traversed repeatedly.

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/parallel_preorder.cpp`
- Purpose: Implements the actual parallel preorder traversal using `oneapi::tbb::parallel_for_each`.
- Key symbols: `Body::operator()(Cell*, feeder<Cell*>&)` updates a cell, resets `ref_count`, decrements successors, and feeds newly ready successors.
- Dependencies/integration: Requires `Graph::get_root_set()` to have initialized `successor` lists and `ref_count` values.
- Risks/study notes: Correctness relies on atomic decrement of successor `ref_count` as the readiness test; comments explicitly note possible false positives from race-detection tools.

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/CMakeLists.txt`
- Purpose: Builds the `square` pipeline example and defines run/perf targets.
- Key symbols/configuration: Sources `gen_input.cpp` and `square.cpp`, links `TBB::tbb` plus threads, adds IntelLLVM/MSVC `_CRT_SECURE_NO_WARNINGS`.
- Dependencies/integration: Reuses shared example CMake macros and passes predefined perf args.
- Risks/study notes: CLI perf args imply the sample expects existing/generated files and optional silent mode.

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/gen_input.cpp`
- Purpose: Generates deterministic numeric input for the squaring pipeline if the file is missing.
- Key symbols: `INPUT_SIZE`, `gen_input`, `generate_if_needed`.
- Dependencies/integration: Called from `square.cpp` before pipeline execution; uses `access()`/`_access()` for existence checks.
- Risks/study notes: Simple sequential file generator; error handling is exception-based here, unlike many older examples.

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/square.cpp`
- Purpose: Demonstrates a 3-stage oneTBB pipeline that reads text integers, squares them, and writes output.
- Key symbols: `TextSlice`, `MyInputFunc`, `MyTransformFunc`, `MyOutputFunc`, `run_pipeline`, globals `MAX_CHAR_PER_INPUT_SLICE`, `InputFileName`, `OutputFileName`, `next_slice`.
- Dependencies/integration: Uses `oneapi::tbb::parallel_pipeline`, `make_filter`, `tbb_allocator`, and shared CLI/thread utilities.
- Risks/study notes: `next_slice` is a global handoff between serial input invocations; transform assumes decimal nonnegative text and uses `long` multiplication without explicit overflow checks beyond a comment; serial input/output filters preserve ordering.

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/CMakeLists.txt`
- Purpose: Builds both benchmark and sample convex-hull executables plus associated run targets.
- Key symbols/configuration: Targets `convex_hull_bench` and `convex_hull_sample`, aggregate custom target `convex_hull`, light/perf args.
- Dependencies/integration: Common CMake helper usage; both binaries link the same TBB/thread libraries.
- Risks/study notes: Two `project()` calls in one file are unusual but tolerated here.

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull.hpp`
- Purpose: Shared configuration, geometry types, random point generation, timing, and CLI/report helpers for convex-hull examples.
- Key symbols/configuration: Namespaces `cfg` and `util`, `point<T>`, `edge<Index>`, `rng`, `GenerateRNDPoint`, `cross_product`, `ParseInputArgs`, `WriteResults`, grain sizes and `numberOfPoints`.
- Dependencies/integration: Included by both benchmark and sample implementations; uses common utility CLI/timing helpers and TBB tick timing.
- Risks/study notes: Defines non-`inline` namespace globals/functions in a header, which is safe only because each executable compiles it into a single linkage unit set; `OUTPUT` is shared mutable global for verbose tracing.

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_bench.cpp`
- Purpose: Houses both serial and multiple parallel QuickHull variants for benchmarking implementation tradeoffs.
- Key symbols/configuration: Compile-time switches `USETBB` and `USECONCVEC`; serial helpers `FindXExtremum`, `SplitByCP`, `divide_and_conquer`, `quickhull`; parallel bodies `FillRNDPointsVector(_buf)`, `FindXExtremum`, `SplitByCP(_buf)`, `initialize`, `divide`.
- Dependencies/integration: Uses oneTBB `parallel_for`, `parallel_reduce`, optionally `concurrent_vector` or locked `std::vector`.
- Risks/study notes: Buffered bodies allocate fixed-size stack arrays sized by grain size and require `simple_partitioner`; comments explicitly acknowledge a race/UB concern around `grow_to_at_least` plus element construction in the sample-style path.

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull_sample.cpp`
- Purpose: Presents the streamlined TBB buffered/concurrent-vector QuickHull variant intended as the main sample.
- Key symbols: `FillRNDPointsVector_buf`, `FindXExtremum`, `SplitByCP_buf`, `initialize`, `divide_and_conquer`, `quickhull`, main benchmarking loop.
- Dependencies/integration: Uses `concurrent_vector`, `parallel_for`, `parallel_reduce`, and helpers/constants from `convex_hull.hpp`.
- Risks/study notes: Same comment acknowledges a strict-UB race during `grow_to_at_least`/write; recursion in `divide_and_conquer` is serial within each split stage, so only point generation and partitioning are parallelized.

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/CMakeLists.txt`
- Purpose: Builds the `pi` reduction example and its run/perf targets.
- Key symbols/configuration: Sources `main.cpp` and `pi.cpp`, links TBB and thread libs, perf args use `auto 100000000000`.
- Dependencies/integration: Standard shared example CMake setup.
- Risks/study notes: Very small build file; performance target intentionally stresses large interval counts.

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/common.h`
- Purpose: Shared types, globals, kernels, and threading wrapper for the pi example.
- Key symbols: `number_t`, `pi_t`, globals `chunk_size`, `num_intervals`, `step`, `silent`, `pi_kernel`, `pi_slice_kernel`, `threading`, `compute_pi_parallel`.
- Dependencies/integration: Included by both `main.cpp` and `pi.cpp`; `threading` abstracts `global_control` lifetime.
- Risks/study notes: `pi_slice_kernel` assumes the passed range length is valid; the chunk abstraction is designed to align with vector-register-friendly multiples.

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/main.cpp`
- Purpose: CLI driver for serial and parallel numerical integration of pi.
- Key symbols/configuration: Defines `chunk_size`, `num_intervals`, `step`, `silent`; implements `compute_pi_serial()` and the main thread-count loop.
- Dependencies/integration: Uses `threading` from `pi.cpp` for parallel runs and shared CLI utilities for `thread_number_range`.
- Risks/study notes: Serial path explicitly handles a tail slice, but the parallel implementation relies on TBB range behavior instead.

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/pi.cpp`
- Purpose: Implements `parallel_reduce`-based pi computation and the `threading` wrapper around `global_control`.
- Key symbols: `reduce_body`, `compute_pi_parallel`, static `std::unique_ptr<tbb::global_control> gc`, `threading` ctor/dtor.
- Dependencies/integration: Consumes kernels and globals from `common.h`; range type is `tbb::blocked_range<number_t>`.
- Risks/study notes: `reduce_body::operator()` calls `pi_slice_kernel(r.begin(), r.size())`, which is incorrect because `pi_slice_kernel` interprets its first argument as an absolute starting index and second as slice length ending at `slice + slice_size`; ranges not aligned to zero likely compute wrong intervals.

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/CMakeLists.txt`
- Purpose: Builds the `primes` example and run/perf targets.
- Key symbols/configuration: Sources `main.cpp`, `primes.cpp`; perf args include `silent auto 1000000000 1000 20`.
- Dependencies/integration: Standard oneTBB example build wiring.
- Risks/study notes: Nothing unusual beyond CLI-dependent perf target setup.

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/main.cpp`
- Purpose: CLI front end for serial or parallel prime counting.
- Key symbols/configuration: `RunOptions`, `ParseCommandLine`, nested loops over thread counts and repeat count.
- Dependencies/integration: Dispatches to `SerialCountPrimes` or `ParallelCountPrimes` from `primes.cpp`, uses TBB tick timing and shared CLI parsing.
- Risks/study notes: Thread range default includes `0`, where `0` means serial mode; output is repeated per repetition, so silent mode matters for perf runs.

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.cpp`
- Purpose: Implements a segmented sieve with both serial and `parallel_reduce` execution.
- Key symbols: `Multiples`, `SieveRange`, `Sieve`, `SerialCountPrimes`, `ParallelCountPrimes`.
- Dependencies/integration: Uses oneTBB `parallel_reduce`, `simple_partitioner`, and `global_control`; `Multiples` encapsulates base-prime generation and per-window striking state.
- Risks/study notes: The parallel algorithm depends on lazy left-to-right splitting semantics and `Multiples::move()` to carry striker state across joins; that is clever but subtle and worth tracing carefully when validating correctness.

## `sources/mold/third-party/tbb/examples/parallel_reduce/primes/primes.hpp`
- Purpose: Public declarations for the primes example.
- Key symbols: `NumberType`, `SerialCountPrimes`, `ParallelCountPrimes`.
- Dependencies/integration: Exposes default thread count via `utility::get_default_num_threads()`.
- Risks/study notes: Thin API header; most complexity lives in implementation.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/CMakeLists.txt`
- Purpose: Builds the `fractal` task-arena example with GUI support and run/perf/light targets.
- Key symbols/configuration: Adds `../../common/gui` subdirectory, links `UI_LIB_fractal`, and configures CLI args like `auto`, frame count, and iteration count.
- Dependencies/integration: Depends on shared GUI support in addition to TBB.
- Risks/study notes: GUI linkage makes this sample less standalone than console-only examples.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.cpp`
- Purpose: Implements Mandelbrot-like pixel computation, rectangular rendering, and two-fractal concurrent scheduling via task arenas/groups.
- Key symbols: `fractal::calc_one_pixel`, `render_rect`, `render`, `run`; `fractal_group::calc_fractal`, `run`, `switch_active`, `mouse_click`, `draw_borders`.
- Dependencies/integration: Uses global `video *v`, `silent`, `schedule_auto`, `grain_size`, TBB `parallel_for`, `blocked_range2d`, `task_group_context`, `task_arena`, `task_group`.
- Risks/study notes: Rendering copies `*this` before `parallel_for`, so interactive updates cancel and restart rather than mutate in-flight work; global `v` ties compute code directly to GUI output; `set_priorities()` is declared in the header but not implemented here.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.hpp`
- Purpose: Declares the fractal renderer and the two-fractal orchestration class.
- Key symbols: `fractal` state (offsets, size, center, magnification, step, iterations), `fractal_group` state (`num_frames`, contexts, arenas, groups, active fractal).
- Dependencies/integration: Uses GUI drawing-memory types and TBB arena/group/context abstractions.
- Risks/study notes: `fractal_group` exposes many high-level control methods that cancel active context execution; correctness depends on cancellation-safe rerender behavior in `fractal.cpp`.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal_video.hpp`
- Purpose: Defines the GUI event adapter connecting keyboard/mouse input to `fractal_group`.
- Key symbols: `fractal_video` subclass of `video`, `on_mouse`, `on_key`, `on_process`, `set_fractal_group`.
- Dependencies/integration: Uses global `v`, global `single`, and `fractal_group` control APIs such as zoom/move/quality changes.
- Risks/study notes: Inline handler definitions keep logic simple; all control inputs bump minimum pending frames to keep the UI refreshing after interaction.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/gui/resource.h`
- Purpose: Win32 resource ID definitions for the fractal GUI.
- Key symbols/configuration: `IDC_MYICON`, `IDD_GUI`, `IDS_APP_TITLE`, `IDI_GUI`, `IDR_MAINFRAME`, etc.
- Dependencies/integration: Windows resource/compiler integration only; not used by core computation.
- Risks/study notes: Pure platform resource metadata.

## `sources/mold/third-party/tbb/examples/task_arena/fractal/main.cpp`
- Purpose: Entry point for GUI or console fractal runs, including CLI parsing and video initialization.
- Key symbols/configuration: Globals `silent`, `single`, `schedule_auto`, `grain_size`; uses `thread_number_range`, `num_frames`, `max_iterations`, and `fractal_video`.
- Dependencies/integration: Chooses between windowed `video.main_loop()` and console-mode direct `fractal_group::run()`.
- Risks/study notes: `threads.first > 0` changes GUI threading behavior, while `threads.last` configures fractal compute concurrency; this dual interpretation is specific to this sample and easy to misread.

## `sources/mold/third-party/tbb/examples/task_group/sudoku/CMakeLists.txt`
- Purpose: Builds the `sudoku` task-group example and defines run/perf targets.
- Key symbols/configuration: Single-source executable `sudoku.cpp`, TBB/thread linkage, IntelLLVM/MSVC warning-suppression define, args pointing at `input1`.
- Dependencies/integration: Uses common example CMake helpers and the repository-local sample input path.
- Risks/study notes: Only build metadata is visible here; runtime behavior depends on the unprovided `sudoku.cpp` and `input1` assets.
