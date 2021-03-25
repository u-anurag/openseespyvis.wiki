# openseespyvis

Welcome to the openseespyvis wiki!

This is a development branch to the commands for OpenSeesPy post-processing.


All functions from OpenSeesPy Get_Rendering can be used here. Some of the newly enhanced/added functions are,

## 1. createODB()

To create and save an output database, 

`createODB("Model","LoadCase", Nmodes=0, deltaT=0.0, monitorEleTags=[], monitorEleType="twoNodeLink", numSections=1, monitorGroupName="GroupName", monitorOutput="deformations", dofs=[])`

## 2. plot_deformedshape()

Plot beam and column hinges modeled as twoNodeLink elements, monitor the damage states,

`plot_deformedshape(Model="Model", LoadCase="LoadCase", tstep = -1, scale = 10, overlap='no', monitorEleTags = [], monitorGroupName="GroupName", 																						monitorOutput="deformations", dof=1, limitStates=[])`

## 3. plot_eleHysteresis()

Plot hysteresis of particular elements,

`plot_eleHysteresis(Model="Model", LoadCase="LoadCase", element=[], monitorGroupName="GroupName", dof=1, limitStates=[])`