# Description
The aim of this project is generate a the 3D mesh of the ground plane segmented from an unstructured three dimensional point cloud data taken from an aerial vehicle. We plan on a multistage approach consisting of filtering, segmentation and three dimensional mesh generation. Mean filtering will be used to reduce the inherent Gaussian white noise found in LIDAR data sets. Segmentation research will be focused mainly on the graph cuts approach as proposed by Boykov et al.. In the final stage the segmented ground point cloud will be made into a 3D mesh using an algorithm based on the work by Scheidegger et al.  
______________
# Timeline
Week 6 
- Gain a basic understanding of the PCL library, run though a few sample point cloud datasets. (Both) 

Week 7 
- Test out the builtin features of the PCL library:
  - mesh generation (Tim)
  - filtering (Bret) 
  - visualization (Both)
- Create a very rudimentary segmentation of the ground plane by hand. (Both)

Week 8 
- First presentation, show before and after filtering, mesh generation and the target ground plane mesh. (Both)

Week 9 
- Research and experiment with different segmentation techniques, focusing on graph cuts. (Both)

Week 10 
- Implement the chosen segmentation algorithm (Bret) 
- Begin researching on the ways to determine the ground plane. (Tim)

Week 11 
- Continue researching and implementing ground plane detection. (Both)

Week 12 
- Integration of the full pipeline (Both)

Week 13 
- Testing/Integration (Bret)
- Write final paper (Tim)

Week 14 
- Testing/Integration (Tim)
- Write final paper (Bret)

Week 15 
- Final presentation

# Libraries
[PCL](http://docs.pointclouds.org/trunk/index.html)
[VTK](http://vtk.org/)
# Datasets
[RIT Imaging Science One](http://dirsapps.cis.rit.edu/3d-rochester/data.html)
[RIT Imaging Science Two](http://www.rit.edu/cos/share2012/downloadarea.php)