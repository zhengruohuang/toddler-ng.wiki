### Boot image structure
```text
--------------------
  Loader
--------------------
  Boot image info
--------------------
  DTB (optional)
--------------------
  Core image
--------------------
```

### Core image structure

### Loader functionality
* Load HAL 
* Set up initial C run-time environment for HAL
* Jump to HAL

### HAL functionality
* Load kernel and set up 1-to-1 mapping for kernel
* Interrupt handling
* Context switch
* Memory mapping management