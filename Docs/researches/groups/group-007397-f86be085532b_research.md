## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/api.hpp`
Public driver-facing raytracer API. Defines `apiflt` precision switch via `USESINGLEFLT`, opaque `SceneHandle`, `apitexture`, texture mode constants, scene/camera/object creation entry points, and Phong constants. Depends on `color`/`vector` types from unseen headers and is the integration seam used by `parse.cpp`, `main.cpp`, and geometry builders. Risk: this header exposes many raw `void *` handles and magic integer modes, so ABI misuse is easy; study it first as the canonical object/scene contract.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apigeom.cpp`
Implements higher-level geometry helpers on top of primitive API calls. `rt_polycylinder()` expands polylines into spheres plus finite cylinders; `rt_heightfield()` and private `rt_sheightfield()` triangulate scalar grids; `rt_landscape()` builds fractal terrain with `subdivide()`/`adjust()`. Depends on `rt_sphere`, `rt_fcylinder`, `rt_tri`, `rt_stri`, vector math, `malloc/free`, and `rand`. Risks: no allocation checks, boundary normals are forced upward, procedural terrain is deterministic from `srand(m*n)`, and heightfield indexing assumes valid `m`,`n`,`field`.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apitrigeom.cpp`
Builds triangle-tessellated approximations of analytic shapes for raster APIs or triangle-only paths. Key routines are `rt_tri_fcylinder()`, `rt_tri_ring()`, `rt_tri_box()`, and `rt_tri_plane()`; `rt_tri_cylinder()` currently delegates to analytic `rt_fcylinder()`, and `rt_tri_sphere()` is empty. Depends on vector macros/helpers and `rt_tri`/`rt_stri`. Risk: naming suggests pure triangulation, but cylinder/plane behavior is mixed and sphere tessellation is unimplemented.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apitrigeom.hpp`
Header for triangle-geometry helper entry points. Declares the triangulated finite cylinder, cylinder, ring, plane, and box helpers used by external code. Depends on `vector` and `apiflt` definitions from prior includes. Study note: there is no sphere declaration here, matching the incomplete implementation state.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/bndbox.cpp`
Implements a bounding-box aggregate object used for acceleration. `newbndbox()` creates a container with custom `object_methods`; `bndbox_intersect()` does slab testing, clips bounded rays, then re-traces enclosed objects with shortened segment endpoints. Depends on `intersect.hpp`, `util.hpp`, `free_objects`, and ray flag conventions. Risk: it uses `free()` instead of `rt_freemem`, assumes child list ownership, and duplicates slab code found elsewhere.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/bndbox.hpp`
Defines the `bndbox` container layout: object header fields, `min/max`, and enclosed `objlist`. Private declarations expose bbox/intersect/free only when `BNDBOX_PRIVATE` is set. Integration role is structural compatibility with the generic `object` dispatch model. Study note: `bndbox` deliberately carries a `texture *tex` even though it is mostly a grouping node.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/box.cpp`
Axis-aligned box primitive implementation. `newbox()` installs `box_methods`; `box_intersect()` performs slab intersection and records entry/exit `t`; `box_normal()` approximates face normal by selecting the largest absolute offset from center. Depends on `add_intersection`, vector math, and `rt_getmem`. Risk: ties in `box_normal()` can produce ambiguous normals on edges/corners, and both entry and exit hits are always emitted.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/box.hpp`
Declares the `box` object shape and its constructor/intersection/normal routines. Fields follow the shared object header convention plus `min/max`. Integration is straightforward analytic primitive support for parser/API calls. Study note: bbox is the box itself, so it is friendly to acceleration structures.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/camera.cpp`
Computes primary rays from scene camera parameters. `camray()` derives image-plane size from resolution, aspect ratio, and zoom; offsets along `camrightvec` and `camupvec`; then returns a ray from `camcent` toward the pixel center with `RT_RAY_REGULAR`. Depends on `scenedef` camera fields and vector helpers. Risk: direction is intentionally left unnormalized and half-pixel sampling is simplistic, so antialiasing/jitter must happen elsewhere.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/camera.hpp`
Minimal camera header exposing `camray(scenedef*, int, int)`. Integration role is to hide ray construction details from tracing code. Study note: all camera model details live in `scenedef`, not in a separate camera object.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/coordsys.cpp`
Texture-coordinate conversion helpers. `xytopolar()`, `xyztocyl()`, and `xyztospr()` map Cartesian points into polar/cylindrical/spherical `u,v`. Depends only on `sqrt`, `acos`, `TWOPI`, and `vector`. Risks: division by zero is possible at the origin or poles, and the formulas encode specific axis/orientation choices that texture code must match.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/coordsys.hpp`
Declares the coordinate-conversion helpers and defines `TWOPI`. Integration role is support for image/parametric texture mapping. Study note: constants are low-precision literals rather than `constexpr` or standard constants.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/cylinder.cpp`
Implements infinite and finite cylinders via shared `cylinder` storage plus two method tables. `newcylinder()`/`newfcylinder()` choose `cylinder_intersect()` vs `fcylinder_intersect()`; `cylinder_normal()` projects the hit to the axis and flips normal for double-sided shading; finite bbox derives from endpoints plus radius. Depends on vector macros, `add_intersection`, and `rt_getmem`. Risks: the infinite-cylinder parallel-ray branch computes `tin/tout` but never adds intersections, finite-cylinder end caps are absent, and several calculations rely on normalized/unnormalized axis mixes.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/cylinder.hpp`
Header for cylinder constructors and private `cylinder` layout. Encodes the usual object header, `ctr`, `axis`, and `rad`, with private intersection/bbox/normal prototypes behind `CYLINDER_PRIVATE`. Integration note: finite and infinite cylinders share one struct and one normal routine.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.cpp`
Volume-rendering support wrapped as a box-like object with custom texture evaluation. `newextvol()` clones selected material fields into an internal `texture` whose `texfunc` is `ext_volume_texture()`; that function ray-marches between box entry/exit, accumulates color/opacities, estimates gradients for diffuse lighting, and falls back to `shade_transmission()`. Depends on `box_intersect`, `box_normal`, global light state, and an external scalar `evaluator`. Risks: repeated slab code, gradient samples can go outside `[0,1]`, no shadowing for volume lighting, and `tex->obj` is used as a type-punned backpointer.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.hpp`
Defines the `extvol` object and declares `newextvol()` plus `ext_volume_texture()`. Important fields are bounds, ambient/diffuse/opacity, sample count, and evaluator callback. Integration role is bridging analytic scene objects with procedural scalar volumes. Study note: it embeds a normal `texture *tex`, so volume objects still participate in generic shading paths.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/global.cpp`
Central definition site for mutable globals shared across the renderer. Exposes `rootobj`, `lightlist`, `numlights`, `numobjects`, `rt_mem_in_use`, `parinitted`, and `graphicswindowopen`. Integration is broad: intersection, shading, memory accounting, and API init all rely on this file. Risk: pervasive global state complicates thread safety and scene reentrancy.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/global.hpp`
Extern declarations for the globals defined in `global.cpp`. It is the shared linkage contract across many translation units. Study note: because scene/object/light state is global, multiple scenes cannot be cleanly isolated without further refactoring.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.cpp`
Implements uniform-grid spatial subdivision and traversal. `engrid_scene()` wraps sufficiently large bounded-object lists into a top-level grid, `engrid_object()` inserts objects into every covered voxel, `engrid_cell()` can recursively replace dense cells with subgrids, and `grid_intersect()` performs 3D DDA traversal with per-ray mailboxing via `ry->mbox` and `serial`. Depends on bbox support for objects, object IDs, vector math, and global `silent_mode`. Risks: `grid_free()` appears to loop incorrectly without advancing `lcur`, index bounds checks use `>` rather than `>=`, unbounded objects stay outside the grid, and ownership/lifetime is subtle.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.hpp`
Declares grid acceleration APIs and, under `GRID_PRIVATE`, the `objectlist`, `grid`, and `gridindex` structs plus voxel conversion macros. Integration role is the internal data model for `render.cpp` acceleration. Study note: grids participate in the same `object_methods` dispatch as ordinary primitives.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imageio.cpp`
Dispatch layer for image loading. `readimage()` chooses a loader based on filename substring, only actually supports PPM and TGA in this subset, maps some failures to warnings, and synthesizes a 2x2 white image via `fakeimage()` when loading fails. Depends on `readppm`, `readtga`, `rt_getmem`, and `rawimage`. Risk: extension detection is substring-based and case-sensitive, unsupported formats silently degrade to white textures, and JPEG support exists elsewhere but is not wired in here.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imageio.hpp`
Defines image loader error codes and declares `readimage(rawimage*)`. Integration role is shared status contract for image-map code and individual decoders. Study note: the interface is read-only; writing is handled elsewhere or omitted.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imap.cpp`
Image-map cache and bilinear sampling implementation. `ResetImages()` clears the global table, `AllocateImage()` interns filenames, `LoadImage()` lazily calls `readimage()`, `ImageMap()` performs bilinear interpolation in `[0,1]` UV space, and `DeallocateImage()` frees pixel data. Depends on `imageio.hpp`, `util.hpp`, and global `imagelist/numimages`. Risks: no bounds check on `numimages < MAXIMGS`, bilinear sampling can read `x2/y2` past the last pixel at `u==1` or `v==1`, and the header typo `ResetImage` vs `ResetImages` can mislead users.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imap.hpp`
Declares image-map management and sampling functions. Integration role is texture subsystem support for `apitexture.imap` modes. Study note: both `ResetImage` and `ResetImages` appear, but only `ResetImages()` is implemented in the visible code.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/intersect.cpp`
Core object-list and hit-list management. `new_objectid()` and `add_object()` manage global IDs and the root list; `intersect_objects()` dispatches through every root object; `reset_intersection()`, `add_intersection()`, `closest_intersection()`, and `shadow_intersection()` manage per-ray hit data and early shadow termination. Depends on `global.cpp` state and `object_methods`. Risks: hit list capacity is defined elsewhere and unchecked here, `free_objects()` assumes a non-null list and frees the final node directly, and `add_intersection()` is append-only rather than sorted.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/intersect.hpp`
Public declarations for object registration and hit-list helpers. Integration role is the central contract between primitives, tracers, and shaders. Study note: `next_intersection()` is declared but not implemented in the provided subset.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/jpeg.cpp`
Optional JPEG decoder shim. Without `USEJPEG`, `readjpeg()` returns `IMAGEUNSUP`; with it, the file uses libjpeg decompression into an RGB buffer. Depends on `imageio.hpp` codes and optionally `jpeglib.hpp`. Risks: the enabled path uses `malloc` instead of tracked allocator and explicitly accepts libjpeg’s fatal `exit()`-based error handling.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/jpeg.hpp`
Simple declaration header for `readjpeg()`. Integration role is optional image-format support. Study note: this decoder is not referenced by `imageio.cpp` in the visible subset.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.cpp`
Implements point lights as intersectable spheres. `newlight()` allocates a `point_light`; `light_intersect()` ignores shadow rays and otherwise solves the sphere hit; `light_normal()` returns the outward sphere normal, flipped if needed. Depends on generic object dispatch and vector math. Risk: lights are treated as unbounded for bbox purposes, so acceleration structures cannot contain them based on bounds.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.hpp`
Defines `point_light` and declares `newlight()`, with private bbox/intersect/normal when `LIGHT_PRIVATE` is set. Integration role is both scene light source and visible emissive object. Study note: emissive behavior comes from `tex->islight`, not from the struct itself.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/machine.hpp`
Platform abstraction include bucket. Pulls in standard C headers, POSIX file headers, and defines `STDTIME`. Integration role is low-level portability glue included almost everywhere. Study note: it is minimal and old-style; most real platform branching happens elsewhere.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/macros.hpp`
Defines frequently used math macros: `MYMAX`, `MYMIN`, `VDOT`, `RAYPNT`, `VSUB`, `VCROSS`. Integration role is performance-oriented inline math across geometry, shading, and intersection code. Risks: macro argument side effects are possible, style is inconsistent with function-based vector helpers, and duplicate naming conventions (`VCROSS` vs `VCross`) coexist.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/main.cpp`
Application entry point and platform-specific startup wrapper. Non-mobile path parses CLI with Intel utility helpers, initializes a scene through `rt_newscene()`/`rt_initialize()` plus `readmodel()`, opens a `tachyon_video` window, and runs `main_loop()`; Win8 and iPhone branches hardcode/demo-load `balls.dat`. Depends on `api.hpp`, `parse.hpp`, UI/video code, oneTBB on some targets, and global display state. Risks: command-line parsing is intentionally narrow, some `argoptions` fields are unused legacy state, and rendering is window-centric even when display is notionally optional.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/objbound.cpp`
Older octree-like bounding-box subdivision path. `dividespace()` computes a global bound then `octreespace()` recursively partitions children into eight `bndbox` regions when object counts exceed a threshold, using `objinside()` and list surgery via `movenextobj()`. Depends on `bndbox`, bbox-capable objects, and shared object list layout. Risks: it assumes bbox results for all objects in `globalbound()`, leaves skipped objects at higher levels, and appears superseded by grid acceleration in `render.cpp`.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/objbound.hpp`
Declares `dividespace()` and private helpers for the octree-style bounder. Integration role is optional scene-acceleration support. Study note: this path is present but not called in the visible renderer.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.cpp`
Text scene-file parser for Tachyon’s custom format. It builds textures in `textable`, parses scene setup and object records with many `Get*` helpers, converts degrees to radians for transformed triangle files, and emits geometry only through the public API (`rt_*`). Depends heavily on `api.hpp`, `FILE*`/`fscanf`, and parser-local `RotMat`. Risks: minimal syntax/error recovery, fixed-size name buffers, no robust bounds checks for texture table growth or file tokens, and case-insensitive token matching is hand-rolled.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/parse.hpp`
Parser API and internal declarations. Publicly exports parse error flags and `readmodel(char*, SceneHandle)`; under `PARSE_INTERNAL` it defines `RotMat`, texture-table types, and all `Get*` helper prototypes. Integration role is scene ingestion for `main.cpp`. Study note: `GetMGFFile()` is declared internally but absent from the provided implementation.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/plane.cpp`
Infinite plane primitive. `newplane()` stores normalized normal and plane constant `d`; `plane_intersect()` solves ray-plane `t`; `plane_normal()` returns the stored normal unchanged. Depends on vector helpers and generic hit insertion. Risk: plane is single equation only, so texture orientation and finite clipping must come from higher layers.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/plane.hpp`
Declares `newplane()` and, privately, the `plane` struct with `d` and `norm`. Integration role is simple analytic primitive support. Study note: bbox always reports unbounded.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ppm.cpp`
PPM reader for binary `P6` files. `getint()` skips `#` comments token-by-token; `readppm()` validates magic, reads width/height/maxval, allocates `3*x*y` bytes, and reads raw pixel data. Depends on `rt_getmem` and image error codes. Risks: opens in text mode `"r"` rather than binary, comment handling is basic, and no maxval scaling is done.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ppm.hpp`
Declares `readppm()`. Integration role is primary image decoder used by `imageio.cpp`. Study note: comments acknowledge format handling is intentionally incomplete.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/pthread.cpp`
Windows emulation layer compiled only with `EMULATE_PTHREADS`. Implements `pthread_create/join/exit` via Win32 threads and mutex operations via `CRITICAL_SECTION`. Depends on `pthread_w.hpp` and Windows APIs. Risks: attributes are ignored, mutex destroy is a no-op, return-value transport narrows through `DWORD`, and behavior is only a compatibility subset.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/pthread_w.hpp`
Header for the Win32 pthread shim. Defines `pthread_t`, stub attr structs, `pthread_mutex_t`, error codes, and function prototypes behind `EMULATE_PTHREADS`. Integration role is portability support for code expecting pthread-like APIs. Study note: types are intentionally minimal and not ABI-compatible with real pthreads.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/quadric.cpp`
Generic quadric-surface primitive. `newquadric()` allocates a zero-centered surface; `quadric_intersect()` solves the quadratic form against a normalized ray; `quadric_normal()` computes the gradient of the implicit equation and flips it toward the viewer. Depends on `quadmatrix`, vector helpers, and hit insertion. Risks: bbox is always unbounded, linear case divides by `Bq` without zero guard, and no constructor in the visible API sets matrix coefficients or texture.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/quadric.hpp`
Defines `quadmatrix`, `quadric`, and the constructor/intersection/normal entry points. Integration role is a low-level implicit surface representation. Study note: because the public API does not mention quadrics here, this looks more like internal/legacy capability.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.cpp`
Top-level scene renderer. `renderscene()` optionally enables grid acceleration with `engrid_scene(&rootobj)` when `scene.boundmode` is enabled, then calls `trace_region()` over the full image; older TGA file output scaffolding is commented out. Depends on tracing, UI/video, global object list, and grid acceleration. Study note: the actual pixel loop is delegated completely to `trace_region()` in unseen code.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.hpp`
Minimal declaration header for `renderscene(scenedef)`. Integration role is the bridge from scene setup to tracing execution. Study note: it passes `scenedef` by value, so scene-wide mutations inside `renderscene()` do not propagate back.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ring.cpp`
Annulus primitive implemented as a plane hit plus radial test. `newring()` stores center/normal/radii; `ring_bbox()` uses a simple sphere-like AABB of `outrad`; `ring_intersect()` computes plane hit and accepts only if distance from center is between inner and outer radii; `ring_normal()` flips toward the incident ray. Depends on vector macros and hit insertion. Risk: bbox ignores plane orientation and can be very loose.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ring.hpp`
Declares `newring()` and, privately, the `ring` layout. Integration role is parser/API support for annular primitives. Study note: like planes, rings rely on normal orientation from the caller and normalize only during shading.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/shade.cpp`
Surface shading core. `shader()` finds the closest hit, evaluates the object’s texture function, accumulates diffuse and optional Phong lighting with per-light shadow rays, then spawns recursive reflection and transmission rays via `shade_reflection()` and `shade_transmission()`; `shade_phong()` computes a half-vector term. Depends on global `lightlist`, intersection machinery, tracing, and many vector/color helpers from unseen headers. Risks: it reuses a shared intersection buffer recursively, shadow rays mutate `incident->serial`, and no Fresnel/refraction model is present.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/shade.hpp`
Declares light-list management plus shading helpers. Integration role is the public interface from tracing code into material/light evaluation. Study note: the API exposes recursive helpers directly, which reflects the renderer’s simple architecture.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/sphere.cpp`
Sphere primitive implementation. `newsphere()` allocates the object; `sphere_bbox()` returns tight bounds; `sphere_intersect()` solves the standard sphere quadratic in a projection form; `sphere_normal()` returns outward normal flipped if backfacing. Depends on hit insertion and vector math. Integration role is foundational primitive used directly and as a building block in `rt_polycylinder()`. Risk: both intersections are appended unsorted and numeric thresholds rely on `SPEPSILON`.

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/sphere.hpp`
Declares `newsphere()` and private `sphere` structure plus helper prototypes. Integration role is analytic primitive definition compatible with generic object dispatch. Study note: this is the cleanest exemplar of the project’s object model: header fields, method table, tight bbox, intersect, normal.
